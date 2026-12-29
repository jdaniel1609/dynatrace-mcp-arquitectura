# Ecosistema IA y MCP en Dynatrace — Guía Ejecutiva y Diagramas

Mapa interactivo y documentación técnica sobre cómo se conectan y autentican los distintos canales de IA y MCP en Dynatrace:

- **Remote MCP Server Oficial** (vía MCP Gateway)
- **Plugins Oficiales** (Claude Desktop, Claude Code, Cursor, VS Code, Antigravity, Devin, Atlassian Rovo, Microsoft Copilot)
- **Dynatrace Assist** (GenAI nativo en UI)
- **CLI `dtctl`** (`Dynatrace/dtctl`)
- **Local MCP Server Deprecado** (`dynatrace-oss/dynatrace-mcp`)

## Cómo ejecutarlo localmente

### Opción 1: Abrir directamente en el navegador
Haz doble clic sobre `index.html` (o en PowerShell: `Start-Process .\index.html`).

### Opción 2: Con servidor web local (Python)
```powershell
python -m http.server 8080
```
Luego abre `http://localhost:8080` en tu navegador.

## Publicar en GitHub Pages
1. Ve a **Settings → Pages** en este repositorio.
2. En **Source**, selecciona **Deploy from a branch** → rama `main` → carpeta `/ (root)` y guarda.
3. En 1–2 minutos quedará publicado como página web interactiva para compartir con gerencia.

## Contenido
- `index.html`: Mapa ejecutivo interactivo (con modo claro/oscuro).
- `docs/arquitectura_flujo_mcp_dynatrace.md`: Diagramas de flujo Mermaid detallados y matriz comparativa.
