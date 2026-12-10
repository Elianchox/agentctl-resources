---
name: vercel-multi-cuenta
description: Úsala cuando un mismo repo se despliega en varias cuentas o proyectos de Vercel, cuando el CLI de Vercel insiste en usar la cuenta logueada globalmente, o cuando necesitás sesiones aisladas por cliente en scripts o CI.
---

# Vercel multi-cuenta sin usar la sesión global

## Principio

El CLI de Vercel lee sus credenciales de un **directorio de configuración**
(`auth.json`). `--global-config <dir>` hace que lea otra carpeta, así que podés
tener una sesión por cuenta al mismo tiempo sin `logout`, `login` ni `switch`.

Tres reglas:

1. Una carpeta por cuenta: `~/.vercel-accounts/<cuenta>`.
2. El proyecto se fija con `VERCEL_ORG_ID` + `VERCEL_PROJECT_ID`, no con `.vercel/`.
3. Todo deploy pasa `--global-config "$VERCEL_CONFIG_DIR"`. Nunca uses la sesión
   por defecto de `vercel login`.

## 1. Login simultáneo por cuenta

```bash
mkdir -p ~/.vercel-accounts/cliente-a
vercel --global-config ~/.vercel-accounts/cliente-a login
vercel --global-config ~/.vercel-accounts/cliente-a whoami   # confirma la cuenta
```

Repetí con una carpeta por cuenta. `vercel switch` **no** sirve para esto:
cambia la sesión global y rompe la automatización.

## 2. Vincular el proyecto y capturar los IDs (una vez por cuenta)

```bash
cd app
vercel --global-config ~/.vercel-accounts/cliente-a \
  link --yes --project cliente-a-landing

cat .vercel/project.json
# { "projectId": "prj_...", "orgId": "team_..." }
```

`.vercel/project.json` se pisa cada vez que linkeás otro proyecto: guardá los
dos IDs y no dependas de ese archivo.

> En cuenta **personal** no pases `--scope`: el CLI responde
> `You cannot set your Personal Account as the scope`. `--scope` es solo para
> equipos. Para fijar la cuenta alcanza con el `orgId`.

> El nombre del proyecto debe ser único: `<proyecto>.vercel.app` es global.
> Usá `cliente-a-landing`, no `cliente-a`.

## 3. Credenciales por proyecto

Creá un archivo por proyecto (gitignored) en `app/.env.vercel.<proyecto>`:

```bash
# Opción sesión (recomendada si no querés manejar tokens)
VERCEL_CONFIG_DIR=/Users/vos/.vercel-accounts/cliente-a
VERCEL_ORG_ID=team_...
VERCEL_PROJECT_ID=prj_...
```

Alternativa con token (sirve para CI o si no podés hacer login):

```bash
vercel --global-config ~/.vercel-accounts/cliente-a tokens create "deploy cliente-a"

# app/.env.vercel.<proyecto>
VERCEL_TOKEN=vcp_...
VERCEL_ORG_ID=team_...
VERCEL_PROJECT_ID=prj_...
```

Nunca commitees `auth.json`, `.env.vercel.*` ni los tokens.

## 4. Script de deploy

```bash
#!/usr/bin/env bash
# scripts/deploy-marca.sh <proyecto> [production|preview]
set -euo pipefail

proyecto="${1:?uso: ./scripts/deploy-marca.sh <proyecto>}"
entorno="${2:-production}"
raiz="$(cd "$(dirname "$0")/.." && pwd)"
envfile="$raiz/.env.vercel.$proyecto"

[[ -f "$envfile" ]] || { echo "Falta $envfile" >&2; exit 1; }
set -a; source "$envfile"; set +a

: "${VERCEL_ORG_ID:?Falta VERCEL_ORG_ID}"
: "${VERCEL_PROJECT_ID:?Falta VERCEL_PROJECT_ID}"
export VERCEL_ORG_ID VERCEL_PROJECT_ID

config_args=()
if [[ -n "${VERCEL_TOKEN:-}" ]]; then
  export VERCEL_TOKEN
elif [[ -n "${VERCEL_CONFIG_DIR:-}" ]]; then
  VERCEL_CONFIG_DIR="${VERCEL_CONFIG_DIR/#\~/$HOME}"
  config_args=(--global-config "$VERCEL_CONFIG_DIR")
else
  echo "Definí VERCEL_TOKEN o VERCEL_CONFIG_DIR en $envfile" >&2
  exit 1
fi

args=("${config_args[@]}")
[[ -n "${VERCEL_SCOPE:-}" ]] && args+=(--scope "$VERCEL_SCOPE")
[[ "$entorno" == "production" ]] && args+=(--prod)

cd "$raiz"
vercel deploy "${args[@]}" --yes --build-env "MARCA=$proyecto"
```

Uso: `./scripts/deploy-marca.sh cliente-a`.

## Qué resuelve cada cosa

| Pieza | Qué fija |
|---|---|
| `--global-config <dir>` | La **cuenta/sesión** (lee `auth.json` de esa carpeta) |
| `VERCEL_TOKEN` | La **cuenta** (tiene precedencia sobre la sesión global) |
| `VERCEL_ORG_ID` | La **organización/team** del proyecto |
| `VERCEL_PROJECT_ID` | El **proyecto** exacto |
| `--scope` | El team; **no** lo uses en cuentas personales |
| `--prod` | Producción (sin esto, preview) |

## Verificar

```bash
vercel --global-config ~/.vercel-accounts/cliente-a whoami   # cuenta correcta
vercel --global-config ~/.vercel-accounts/cliente-a deploy --prod --yes
```

El log del deploy debe mostrar el `orgId`/`projectId` esperado y una URL
`<proyecto>-<hash>-<scope>.vercel.app` con el alias de producción.

## Errores comunes

| Error | Causa / solución |
|---|---|
| "Vercel CLI no tiene perfiles, usá tokens" | Falso: `--global-config` aísla la sesión por carpeta. |
| `You cannot set your Personal Account as the scope` | Quitaste `--scope` en cuenta personal. |
| Deploy va a la cuenta equivocada | Faltó `--global-config` o exportar `VERCEL_ORG_ID`. |
| Un proyecto pisa a otro | `.vercel/project.json` compartido: usá los IDs del `.env.vercel.*`. |
| `401` o "not authorized" | La sesión de esa carpeta expiró: repetí `login` con `--global-config`. |
| `command not found: vercel` | `pnpm add -g vercel` o `pnpm dlx vercel@latest ...`. |

## Instalar esta skill con agentctl

```bash
agentctl add vercel-multi-cuenta -t opencode      # o -t claude-code,codex
```

Queda en `.opencode/skills/vercel-multi-cuenta/SKILL.md` (o el target elegido)
del proyecto.
