# GenMedia Skills — Guía de instalación (Claude Code)

Este documento explica cómo dejar **funcionales** las skills de generación de medios
guardadas en `.claude/skills/`, adaptadas de
[`GoogleCloudPlatform/vertex-ai-creative-studio`](https://github.com/GoogleCloudPlatform/vertex-ai-creative-studio/tree/main/experiments/mcp-genmedia/skills)
(licencia Apache-2.0).

Una skill (`SKILL.md`) por sí sola solo son **instrucciones**. Para que realmente generen
imagen/video/audio necesitas conectar los **servidores MCP** de Google (binarios Go) que
esas instrucciones invocan. Sin esos servidores, Claude Code cargará la skill pero no
tendrá con qué ejecutarla.

## 1. Qué se guardó

```
.claude/skills/
├── genmedia-image-artist/     # Generación/edición de imágenes (Nano Banana)
├── genmedia-video-editor/     # Generación de video (Veo) + edición con FFmpeg
├── genmedia-audio-engineer/   # Música, TTS y mezcla de audio
├── genmedia-voice-director/   # Dirección actoral de voces TTS (Gemini)
├── genmedia-producer/         # Orquestador de flujos completos
├── story-generator/           # Storybooks multimedia completos (+ scripts Python)
├── build-mcp-genmedia/        # Compila los servidores MCP desde código fuente
└── install-mcp-genmedia/      # Instala binarios precompilados de los servidores MCP
```

Las dos últimas (`build-mcp-genmedia`, `install-mcp-genmedia`) no generan medios: son
**skills de instalación** — Claude Code puede usarlas para automatizar los pasos de este
documento.

## 2. Qué servidor MCP necesita cada skill

| Skill | Servidores MCP requeridos | Qué hacen |
|---|---|---|
| `genmedia-image-artist` | `nanobanana` | Genera/edita imágenes (Gemini Image / Nano Banana) |
| `genmedia-video-editor` | `veo`, `avtool` | Genera video (Veo 3.1) y lo edita/combina (FFmpeg) |
| `genmedia-audio-engineer` | `chirp3-hd`, `lyria`, `gemini-multimodal`, `avtool`, `nanobanana` | TTS, música (Lyria), mezcla de audio |
| `genmedia-voice-director` | `gemini-multimodal` (y opcional `chirp3-hd`) | TTS expresivo con "dirección actoral" |
| `genmedia-producer` | `veo`, `lyria`, `gemini-multimodal`, `nanobanana`, `avtool` | Orquesta todo lo anterior |
| `story-generator` | Todos los anteriores + Python 3 local | Pipeline completo de storybook en video |

En total son **6 servidores MCP** (todos escritos en Go, viven en el mismo repo bajo
`experiments/mcp-genmedia/mcp-genmedia-go/`):

| Nombre del servidor | Binario | Función | Requiere GCP |
|---|---|---|---|
| `nanobanana` | `mcp-nanobanana-go` | Imagen (Gemini/Nano Banana) | Sí (Vertex AI) |
| `veo` | `mcp-veo-go` | Video (Veo 3.1) | Sí (Vertex AI + bucket GCS) |
| `lyria` | `mcp-lyria-go` | Música (Lyria) | Sí (Vertex AI) |
| `gemini-multimodal` | `mcp-gemini-go` | TTS/multimodal Gemini | Sí (Vertex AI o API key) |
| `chirp3-hd` | `mcp-chirp3-go` | TTS Chirp3-HD | Sí (Vertex AI) |
| `avtool` | `mcp-avtool-go` | Wrapper de FFmpeg | No (pero necesita `ffmpeg` instalado localmente) |

## 3. Prerrequisitos de Google Cloud

1. Un **proyecto de Google Cloud** con facturación activa (⚠️ estos modelos generan
   **cargos por uso** — Veo, Lyria e Imagen no son gratis).
2. Habilitar la **Vertex AI API**:
   ```bash
   gcloud services enable aiplatform.googleapis.com --project=TU_PROJECT_ID
   ```
3. Autenticarte con credenciales por defecto de aplicación (ADC):
   ```bash
   gcloud auth application-default login
   ```
4. Para `veo`, un **bucket de Cloud Storage** (`gs://tu-bucket`) donde se escriben los
   videos generados.
5. Para `avtool`, tener **`ffmpeg`** instalado en el sistema (`apt install ffmpeg` /
   `brew install ffmpeg`).

## 4. Instalar los binarios de los servidores MCP

Tienes dos caminos — usa el que prefieras (o deja que la skill correspondiente lo haga
por ti):

### Opción A — Binarios precompilados (rápido, recomendado)

```bash
curl -sL https://raw.githubusercontent.com/GoogleCloudPlatform/vertex-ai-creative-studio/main/experiments/mcp-genmedia/mcp-genmedia-go/install-online.sh | bash
```

Esto detecta tu SO/arquitectura y descarga los 6 binarios en `~/.local/bin/`.
Asegúrate de que esa carpeta esté en tu `PATH`.

*(Esto es exactamente lo que automatiza la skill `install-mcp-genmedia` — puedes
pedirle a Claude Code "usa la skill install-mcp-genmedia" y seguirá estos pasos.)*

### Opción B — Compilar desde el código fuente (si necesitas la última versión o los
binarios precompilados fallan)

Requiere Go ≥ 1.26:
```bash
git clone --depth=1 https://github.com/GoogleCloudPlatform/vertex-ai-creative-studio /tmp/vertex-ai-creative-studio
cd /tmp/vertex-ai-creative-studio/experiments/mcp-genmedia/mcp-genmedia-go
for s in mcp-nanobanana-go mcp-veo-go mcp-lyria-go mcp-gemini-go mcp-chirp3-go mcp-avtool-go; do
  go build -o "$HOME/.local/bin/$s" "./$s/"
done
```

*(Esto es lo que automatiza la skill `build-mcp-genmedia`, con su script
`.claude/skills/build-mcp-genmedia/scripts/build.sh` — pensado originalmente para
contenedores con `/tmp` con permisos de ejecución; ajusta `OUT_DIR` si tu entorno no
tiene esa restricción.)*

## 5. Registrar los servidores en Claude Code

Claude Code lee servidores MCP desde un archivo `.mcp.json` en la raíz del proyecto (o
puedes registrarlos con el comando `claude mcp add`). Crea/edita `.mcp.json`:

```json
{
  "mcpServers": {
    "nanobanana": {
      "command": "/home/TU_USUARIO/.local/bin/mcp-nanobanana-go",
      "env": { "PROJECT_ID": "TU_PROJECT_ID", "LOCATION": "us-central1" }
    },
    "veo": {
      "command": "/home/TU_USUARIO/.local/bin/mcp-veo-go",
      "env": { "PROJECT_ID": "TU_PROJECT_ID", "LOCATION": "us-central1" }
    },
    "lyria": {
      "command": "/home/TU_USUARIO/.local/bin/mcp-lyria-go",
      "env": { "PROJECT_ID": "TU_PROJECT_ID", "LOCATION": "us-central1" }
    },
    "gemini-multimodal": {
      "command": "/home/TU_USUARIO/.local/bin/mcp-gemini-go",
      "env": { "PROJECT_ID": "TU_PROJECT_ID", "LOCATION": "us-central1" }
    },
    "chirp3-hd": {
      "command": "/home/TU_USUARIO/.local/bin/mcp-chirp3-go",
      "env": { "PROJECT_ID": "TU_PROJECT_ID", "LOCATION": "us-central1" }
    },
    "avtool": {
      "command": "/home/TU_USUARIO/.local/bin/mcp-avtool-go"
    }
  }
}
```

Equivalente por CLI, servidor por servidor:
```bash
claude mcp add nanobanana /home/TU_USUARIO/.local/bin/mcp-nanobanana-go \
  --env PROJECT_ID=TU_PROJECT_ID --env LOCATION=us-central1
```

Solo necesitas registrar los servidores que usarás según la tabla del punto 2
(por ejemplo, si solo quieres `genmedia-image-artist`, con registrar `nanobanana`
alcanza).

## 6. Activar las skills

1. Reinicia/recarga la sesión de Claude Code para que detecte los nuevos servidores MCP
   y las skills en `.claude/skills/`.
2. Verifica que las herramientas aparecen disponibles (deberían listarse como
   `mcp__nanobanana__...`, `mcp__veo__...`, etc.).
3. Invoca la skill pidiendo la tarea correspondiente (ej. "genera una imagen de...") o
   por nombre explícito.

> **Nota sobre nombres de herramientas:** el campo `allowed-tools` de estos `SKILL.md`
> usa la convención de Gemini CLI/Antigravity (`mcp_nanobanana_nanobanana_image_generation`,
> guión bajo simple). Claude Code nombra las herramientas MCP como
> `mcp__<servidor>__<herramienta>` (doble guión bajo). Esto no impide que la skill
> funcione — Claude Code igual podrá usar la herramienta si el servidor está registrado
> — pero si algún día restringes permisos por nombre exacto, ajusta esa lista al formato
> de Claude Code.

## 7. Costos

Nano Banana (imagen), Veo (video) y Lyria (música) son modelos de pago por uso en
Vertex AI. Antes de dejar `genmedia-producer` o `story-generator` corriendo flujos
largos automáticos, revisa los precios en la consola de Google Cloud para tu proyecto.
