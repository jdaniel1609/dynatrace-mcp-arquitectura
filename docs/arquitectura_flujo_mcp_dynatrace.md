# Diagramas de Flujo: Ecosistema MCP, `dtctl`, Plugins y Dynatrace Assist

Este documento detalla la arquitectura, requerimientos mínimos y flujos de autenticación de las cinco vías de interacción con Dynatrace para agentes de IA y usuarios.

---

## 1. Diagrama General de Arquitectura y Autenticación (Vista Completa)

```mermaid
flowchart TD
    subgraph Clientes["1. Clientes, IDEs, CLIs y UI"]
        PLUGINS["Plugins Oficiales y Clientes MCP (Claude Desktop, Claude Code, Cursor, Antigravity, Devin, VS Code, Rovo, MS Copilot)"]
        LOCAL_IDE["Cliente MCP Local stdio/HTTP (IDE ejecutando npx local)"]
        DTCTL["Herramienta CLI dtctl (Terminal local o Pipeline CI/CD)"]
        ASSIST["Dynatrace Assist - GenAI en UI Web (Notebooks, Dashboards, Chat)"]
    end

    subgraph LocalProc["2. Ejecución en Máquina del Usuario (Solo vía deprecada)"]
        LOCAL_MCP["Local MCP Server DEPRECADO (dynatrace-oss/dynatrace-mcp en Node.js v24+)"]
    end

    subgraph AuthLayer["3. Capa de Identidad y Autenticación Dynatrace"]
        PT["Platform Token (dt0s16.*) - Header Authorization Bearer"]
        SSO_WEB["Sesión Web SSO Corporativo (OIDC / SAML en Navegador)"]
        OAUTH_PKCE["OAuth 2.0 Auth Code Flow por Navegador (SSO -> Keyring del SO)"]
        OAUTH_M2M["OAuth 2.0 Client Credentials (dt0s02.* Client ID + Secret)"]
    end

    subgraph DTPlatform["4. Plataforma Dynatrace SaaS (.apps.dynatrace.com)"]
        GW["MCP Gateway (/platform-reserved/mcp-gateway/v0.1)"]
        REM_MCP["Remote MCP Server Oficial (App dynatrace-mcp del Hub)"]
        APIS["APIs de Plataforma (/platform/storage, /platform/davis, /platform/app-engine)"]
        GRAIL["Grail, Smartscape y Davis AI (Logs, Métricas, Spans, Eventos, Problemas)"]
        AUDIT["Auditoría y Costos en dt.system.events (AUDIT_EVENT y BILLING_USAGE_EVENT)"]
    end

    PLUGINS -->|"Requiere DT_ENVIRONMENT + DT_PLATFORM_TOKEN"| PT
    PT -->|"Valida Doble Llave: Política IAM + Scopes Token"| GW
    GW -->|"Requiere mcp-gateway:servers:read e invoke"| REM_MCP
    REM_MCP -->|"Ejecuta tools (execute-dql, create-dql, query-problems)"| APIS

    ASSIST -->|"Autentica con login normal del usuario"| SSO_WEB
    SSO_WEB -->|"Permisos davis-copilot:* y ai:operator:execute"| GW
    SSO_WEB -->|"Consultas directas de UI"| APIS

    LOCAL_IDE -->|"Levanta proceso local"| LOCAL_MCP
    LOCAL_MCP -->|"Opción 1 (Mínima): Solo DT_ENVIRONMENT (dt0s12.local-dt-mcp-server)"| OAUTH_PKCE
    LOCAL_MCP -->|"Opción 2: DT_PLATFORM_TOKEN"| PT
    LOCAL_MCP -->|"Opción 3: OAUTH_CLIENT_ID + SECRET"| OAUTH_M2M
    OAUTH_PKCE -->|"NO pasa por MCP Gateway - Valida app-engine:apps:run"| APIS
    OAUTH_M2M -->|"Token M2M con scopes de cada tool"| APIS

    DTCTL -->|"Opción 1 (PC): dtctl auth login"| OAUTH_PKCE
    DTCTL -->|"Opción 2 (CI/CD): set-credentials --token"| PT
    DTCTL -->|"Opción 3 (CI/CD): DTCTL_CLIENT_ID + SECRET"| OAUTH_M2M
    PT -->|"Si viene de dtctl o MCP Local va directo a APIs REST"| APIS

    APIS -->|"Verifica storage:buckets:read + tablas Grail"| GRAIL
    GW -->|"Registra caller.type = mcp o internal"| AUDIT
    APIS -->|"Registra token, client.id y query_id"| AUDIT
```

---

## 2. Flujo Detallado por Objeto: Requerimientos y Autenticación Mínima

### A. Plugins Oficiales (Claude Desktop y demás clientes) + Remote MCP Server Oficial

> [!IMPORTANT]
> **¿Cómo se relacionan?** Todos los plugins oficiales actuales de [`Dynatrace/dynatrace-for-ai`](file:///c:/Users/jangulpa/OneDrive%20-%20NTT%20DATA%20EMEAL/Documentos/Dynatrace%20Info/dynatrace-for-ai/README.md) se conectan al **Dynatrace Remote MCP Server** a través del **MCP Gateway**. No instalan servidores locales ni requieren Node.js.

**Plugins y clientes incluidos en este flujo:**
- **Con Plugin / Paquete oficial:** **Claude Desktop** (conector remoto o bundle), **Claude Code** (`dynatrace@claude-plugins-official`), **Cursor** (Cursor Marketplace), **Google Antigravity** (Marketplace `Dynatrace`), **Devin** (Devin Marketplace), **Gemini CLI**.
- **Por URL remota / Registro MCP (`io.github.Dynatrace/dynatrace-for-ai`):** **VS Code (GitHub Copilot)**, **JetBrains IDEs**, **Windsurf**, **Cline / Roo Code**, **OpenCode**, **Codex CLI**, **Amazon Q**, **Atlassian Rovo**, **Microsoft Copilot Studio**, **ChatGPT**.

```mermaid
flowchart LR
    U["Usuario en Claude Desktop / Cursor / VS Code / Antigravity / Claude Code"] --> C1{"¿App Dynatrace MCP Server instalada en el Hub del tenant?"}
    C1 -->|"No"| ERR1["Fallo: Instalar app desde Dynatrace Hub"]
    C1 -->|"Sí"| C2{"¿Usuario tiene permiso platform-token:tokens:write?"}
    C2 -->|"No"| ADM["Un Admin con platform-token:tokens:manage debe crearle el token"]
    C2 -->|"Sí"| GEN["Usuario crea Platform Token (dt0s16.*) en myaccount.dynatrace.com"]
    ADM --> GEN
    GEN --> CFG["Configura en el Plugin solo 2 datos: DT_ENVIRONMENT (.apps.dynatrace.com) y DT_PLATFORM_TOKEN"]
    CFG --> GW_CHECK{"MCP Gateway valida Doble Llave: ¿Política IAM del Grupo Y Scopes del Token tienen mcp-gateway:servers:read + invoke?"}
    GW_CHECK -->|"Falta en Política IAM o en Token"| ERR403["403 Forbidden (Bloqueado en la puerta)"]
    GW_CHECK -->|"Ambos lo tienen"| SRV["Entra al Remote MCP Server (dynatrace-mcp)"]
    SRV --> TOOL{"¿Qué tool invoca el agente?"}
    TOOL -->|"execute-dql / query-problems"| ST["Valida storage:buckets:read + storage:logs/events/spans:read"]
    TOOL -->|"create-dql / explain-dql"| CP["Valida davis-copilot:nl2dql:execute / dql2nl:execute"]
    TOOL -->|"analyzers / forecast"| DV["Valida davis:analyzers:read + execute"]
```

---

### B. Local MCP Server Deprecado (`dynatrace-oss/dynatrace-mcp`)

> [!WARNING]
> **Diferencia crítica con el Remote MCP Server:** Este servidor ([`dynatrace-mcp`](file:///c:/Users/jangulpa/OneDrive%20-%20NTT%20DATA%20EMEAL/Documentos/Dynatrace%20Info/dynatrace-mcp/README.md), deprecado desde v2.1.2) corre como un proceso **Node.js v24+** en la PC del usuario (incluyendo el antiguo bundle `.mcpb` local para Claude Desktop). **Se salta el MCP Gateway**, por lo que las políticas `mcp-gateway:*` **no lo restringen**.

```mermaid
flowchart TD
    REQ["Requisito en PC: Node.js v24+ y DT_ENVIRONMENT (https://tenant.apps.dynatrace.com)"] --> MODE{"¿Qué credenciales configuró el usuario?"}

    MODE -->|"1. Ninguna (Mínimo posible)"| BROWSER["Flujo OAuth Auth Code: Usa cliente público dt0s12.local-dt-mcp-server y abre Navegador SSO"]
    MODE -->|"2. DT_PLATFORM_TOKEN"| PTOK["Usa Platform Token (dt0s16.*) directo en Header Bearer"]
    MODE -->|"3. OAUTH_CLIENT_ID + SECRET"| M2M["Flujo Client Credentials (dt0s02.*) contra sso.dynatrace.com"]

    BROWSER --> STARTUP{"Test obligatorio al arrancar: getEnvironmentInformation()"}
    PTOK --> STARTUP
    M2M --> STARTUP

    STARTUP -->|"¿Tiene scope app-engine:apps:run?"| OK_START["Conexión exitosa: Servidor MCP local listo"]
    STARTUP -->|"Sin app-engine:apps:run"| FAIL_START["Error de autenticación: El proceso local se cierra"]

    OK_START --> CALL["Llamada directa a APIs REST de Dynatrace (sin pasar por MCP Gateway)"]
    CALL --> PERM["Evalúa los mismos permisos storage:*:read y davis:* que el usuario ya tiene en la UI Web"]
```

---

### C. Herramienta CLI `dtctl` (`Dynatrace/dtctl`)

Diseñada tanto para operadores humanos como para agentes de IA (con modo `--agent` y su propia skill [`dtctl`](file:///c:/Users/jangulpa/OneDrive%20-%20NTT%20DATA%20EMEAL/Documentos/Dynatrace%20Info/dtctl/skills/dtctl/SKILL.md)). Tampoco pasa por el MCP Gateway: consume directamente las APIs de plataforma.

```mermaid
flowchart LR
    INST["Requisito: Binario dtctl instalado + URL .apps.dynatrace.com"] --> ENV_TYPE{"¿Dónde se ejecuta?"}

    ENV_TYPE -->|"En PC (Humano o Agente local)"| LOGIN["dtctl auth login (Abre navegador SSO OAuth + guarda en Keyring con auto-refresh)"]
    ENV_TYPE -->|"En CI/CD con Platform Token"| TOK["dtctl config set-credentials --token dt0s16.*"]
    ENV_TYPE -->|"En CI/CD con OAuth Client"| OAC["Variables DTCTL_CLIENT_ID + DTCTL_CLIENT_SECRET (dt0s02.*) + DTCTL_ACCOUNT_URN"]

    LOGIN --> EXEC["Ejecuta comandos (dtctl query, get workflows, apply dashboard)"]
    TOK --> EXEC
    OAC --> EXEC

    EXEC --> API_CHECK["APIs de Plataforma validan únicamente el scope del comando ejecutado (ej. storage:buckets:read para query)"]
```

---

### D. Capacidades MCP y GenAI mediante Dynatrace Assist (UI Nativa)

Cuando el usuario interactúa desde el navegador dentro de Dynatrace con **Dynatrace Assist / Davis CoPilot**, no configura tokens manuales: aprovecha su sesión web activa y el motor agéntico interno invoca las herramientas (incluidas las del MCP Server / Gateway interno).

```mermaid
flowchart LR
    WEB["Usuario inicia sesión en https://tenant.apps.dynatrace.com"] --> SSO["Autenticación SSO Web (OIDC / SAML - Sin Platform Token)"]
    SSO --> CHECK_ASSIST{"¿Política IAM del usuario permite Assist / CoPilot?"}
    CHECK_ASSIST -->|"Requiere mínimo"| SCOPES["app-engine:apps:run + davis-copilot:conversations:execute"]
    SCOPES --> AGENT["Orquestador GenAI de Dynatrace Assist"]
    AGENT -->|"Razonamiento LLM (consume AI Units)"| LLM["Genera o explica DQL (nl2dql / dql2nl) y orquesta pasos (ai:operator:execute)"]
    AGENT -->|"Invoca tools MCP / Plataforma (consume AI Function Standard Call)"| MCP_INT["MCP Gateway / Tools internas (requiere mcp-gateway:servers:read + invoke y storage:*:read)"]
    MCP_INT --> DATA["Consulta Grail respetando permisos de buckets/tablas del usuario (caller.type = internal)"]
```

---

## 3. Tabla Resumen Comparativa (Mínimos de Autenticación y Funcionamiento)

| Objeto | ¿Dónde corre? | ¿Pasa por MCP Gateway? | Tipo de Autenticación | Lo mínimo estricto para autenticar y conectar | Huella en `dt.system.events` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Remote MCP Server Oficial** *(con soporte Dynatrace)* | En la nube de Dynatrace SaaS (App del Hub) | **Sí** | `Platform Token` (`dt0s16.*`) por HTTP Bearer | 1. App MCP instalada en Hub.<br>2. `DT_ENVIRONMENT` (`.apps.`) + `DT_PLATFORM_TOKEN`.<br>3. `mcp-gateway:servers:read` y `mcp-gateway:servers:invoke` en **Política IAM y Token** (+ `storage:buckets:read` para DQL). | `caller.type == "mcp"`, `client.source` inicia con `dynatrace-mcp`, `AUDIT_EVENT` con `dt0s16.*` |
| **Claude Desktop y todos los Plugins Oficiales** *(Cursor, Claude Code, Antigravity, VS Code, Rovo, etc.)* | Cliente en IDE/App conectado por HTTPS al Remote MCP | **Sí** | `Platform Token` (`dt0s16.*`) configurado en el plugin | Exactamente los mismos 2 valores en el plugin (`DT_ENVIRONMENT` + `DT_PLATFORM_TOKEN`) con los scopes `mcp-gateway:*` arriba indicados. | Igual al Remote MCP Server (`caller.type == "mcp"`) |
| **Local MCP Server (Deprecado)** *(`dynatrace-oss/dynatrace-mcp`)* | En tu PC con **Node.js v24+** (`npx`) | **No** *(llama directo a APIs REST)* | 1. **OAuth Navegador** *(por defecto)*<br>2. `Platform Token`<br>3. `OAuth Client` (`dt0s02.*`) | **Modo mínimo:** Solo poner `DT_ENVIRONMENT`, iniciar sesión SSO en navegador y que el usuario tenga **`app-engine:apps:run`** (+ `storage:buckets:read` para DQL). | `authentication.client.id == "dt0s12.local-dt-mcp-server"` y `client.client_context` contiene `"dynatrace-mcp"` |
| **Herramienta CLI `dtctl`** *(`Dynatrace/dtctl`)* | Binario local en PC o runner CI/CD | **No** *(llama directo a APIs REST)* | 1. **OAuth Navegador** (`dtctl auth login`)<br>2. `Platform Token`<br>3. `OAuth Client` (`dt0s02.*`) | **Modo mínimo en PC:** Binario `dtctl` + `dtctl auth login` con URL `.apps.dynatrace.com` + login SSO en navegador y el scope del recurso a consultar (ej. `storage:buckets:read`). | `client.client_context` JSON con `"agent"` (ej. `"dtctl"`); `ai_generated == false` |
| **Dynatrace Assist (GenAI)** | Dentro de la UI web de Dynatrace SaaS | **Interno** *(usa capacidades agénticas y tools MCP)* | **Sesión Web SSO** (`OIDC` / `SAML`) del navegador | Acceso web al tenant + permisos IAM `app-engine:apps:run`, `davis-copilot:conversations:execute` (y `mcp-gateway:*` + `storage:*:read` para ejecutar tools sobre datos). | `caller.type == "internal"`, `event.type == "AI Units"` / `"AI Function Standard Call"`, sin token `dt0s16.*` |
