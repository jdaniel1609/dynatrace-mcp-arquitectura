# Ecosistema IA y MCP en Dynatrace — Mapa Ejecutivo Interactivo

Mapa visual interactivo y documentación técnica sobre cómo se conectan, autentican y gobiernan los 5 canales de IA y MCP en Dynatrace:

- **Plugins Oficiales y Clientes MCP** (Claude Desktop, Claude Code, Cursor, VS Code, Antigravity, Devin, Atlassian Rovo, Microsoft Copilot)
- **Remote MCP Server Oficial** (SaaS detrás del MCP Gateway)
- **Dynatrace Assist** (GenAI nativo en la UI web)
- **CLI `dtctl`** (`Dynatrace/dtctl`)
- **Local MCP Server Deprecado** (`dynatrace-oss/dynatrace-mcp`)

🌐 **Versión Web Interactiva (GitHub Pages):** https://jdaniel1609.github.io/dynatrace-mcp-arquitectura/

---

## Contenido del repositorio

| Archivo | Descripción |
| :--- | :--- |
| `index.html` | Mapa ejecutivo interactivo autocontenido (con modo claro/oscuro, flujo interactivo por canal y matriz de decisión). |
| `docs/arquitectura_flujo_mcp_dynatrace.md` | Diagramas de flujo detallados en formato Mermaid y tabla técnica de auditoría en `dt.system.events`. |
| `README.md` | Esta guía de uso local, personalización y despliegue. |

---

## Guía paso a paso para usarlo localmente

### Paso 1: Clonar el repositorio
Abre PowerShell (Windows) o una terminal (macOS/Linux) y ejecuta:

```bash
git clone https://github.com/jdaniel1609/dynatrace-mcp-arquitectura.git
cd dynatrace-mcp-arquitectura
```

### Paso 2: Ejecutar el diagrama interactivo en tu máquina

Elige cualquiera de estas 3 formas (no requiere instalar dependencias ni compilar):

#### Opción A: Abrir directo en el navegador (más rápida)
- **Windows (Explorador):** haz doble clic sobre `index.html`.
- **Windows (PowerShell):**
  ```powershell
  Start-Process .\index.html
  ```
- **macOS:** `open index.html`
- **Linux:** `xdg-open index.html`

#### Opción B: Con servidor local usando Python (recomendada para presentar)
```powershell
python -m http.server 8080
```
Luego abre en tu navegador: **`http://localhost:8080`** *(presiona `Ctrl + C` en la terminal para detenerlo)*.

#### Opción C: Con Node.js o VS Code
- **Con Node.js:**
  ```bash
  npx -y serve . -l 8080
  ```
  Y abre `http://localhost:8080`.
- **Con VS Code:** abre la carpeta en VS Code, instala la extensión **Live Server**, haz clic derecho sobre `index.html` y elige **Open with Live Server**.

---

## Cómo personalizar y aplicar cambios

1. **Editar textos, políticas o nombres de ejemplo:**
   - Abre `index.html` y edita el objeto `const DATA = { ... }` en la etiqueta `<script>` (ahí viven los requisitos mínimos, flujo de autenticación y notas de gobierno de cada uno de los 5 canales).
   - Si deseas editar los diagramas Mermaid técnicos, modifica `docs/arquitectura_flujo_mcp_dynatrace.md`.
2. **Publicar tus cambios en la web de GitHub Pages:**
   ```bash
   git add .
   git commit -m "Actualización del mapa ejecutivo MCP"
   git push origin main
   ```
   GitHub Pages reconstruirá y actualizará automáticamente https://jdaniel1609.github.io/dynatrace-mcp-arquitectura/ en ~1 minuto.
