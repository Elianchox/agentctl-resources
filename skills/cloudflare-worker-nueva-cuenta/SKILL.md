---
name: cloudflare-worker-nueva-cuenta
description: Úsala cuando necesites desplegar un Cloudflare Worker (con KV y secretos) en una cuenta o proyecto nuevo, cuando no quieras que `wrangler login` abra el navegador, o cuando quieras repetir un despliegue de Worker de forma reproducible en otro proyecto.
---

# Desplegar un Cloudflare Worker en una cuenta nueva

## Principio

Wrangler guarda la sesión OAuth y el estado por proyecto. Un despliegue
reproducible tiene cuatro piezas separadas:

1. **Cuenta**: se elige con el login (o con `CLOUDFLARE_API_TOKEN` +
   `CLOUDFLARE_ACCOUNT_ID`).
2. **Recursos**: el namespace KV se crea una vez y su `id` queda en
   `wrangler.toml`.
3. **Secretos**: `ADMIN_TOKEN` y similares van con `wrangler secret put`,
   nunca en el código.
4. **Código**: `worker.js` + `wrangler.toml`, y se despliega con
   `wrangler deploy`.

Todo se ejecuta **dentro de la carpeta del worker**.

## 1. Confirmar la cuenta

```bash
npx wrangler whoami
```

Si no es la cuenta correcta, cierra sesión y vuelve a entrar:

```bash
npx wrangler logout
```

## 2. Iniciar sesión sin abrir el navegador

```bash
npx wrangler login --browser false
```

`--browser false` significa que **Wrangler no abre el navegador por ti**; el
enlace lo abres tú manualmente. El comando imprime un enlace
`https://dash.cloudflare.com/oauth2/auth?...` y queda esperando el callback en
`localhost:8976`. Abre ese enlace en la cuenta nueva, autoriza, y Wrangler
termina solo.

Si tras `wrangler logout` ejecutas `whoami`, fallará porque no hay sesión:
primero haz `login`, luego `whoami`.

- En una máquina remota o contenedor donde `localhost:8976` no es alcanzable,
  usa el flujo de dispositivo (soportado en Wrangler 4):

  ```bash
  npx wrangler login --device
  ```

- Verifica siempre después:

  ```bash
  npx wrangler whoami
  ```

### Varias cuentas a la vez

El login normal es una sesión global. Para no pisarla entre clientes:

- Opción A (recomendada para CI): un **API token** por cuenta en `.dev.vars`
  o en el entorno del proyecto:

  ```bash
  export CLOUDFLARE_API_TOKEN=...
  export CLOUDFLARE_ACCOUNT_ID=...
  ```

  Con esas dos variables, `wrangler deploy` no usa la sesión global.

- Opción B: `wrangler logout` / `wrangler login` al cambiar de cuenta. Es
  correcto pero no simultáneo.

## 3. Crear el namespace KV

```bash
npx wrangler kv namespace create <nombre-del-kv>
```

La salida imprime un snippet con el `binding` y el `id`. Según la versión de
Wrangler puede venir como JSON o como TOML:

```json
{ "kv_namespaces": [ { "binding": "mpa_kv", "id": "415d96..." } ] }
```

Copia el `id`. El **binding** del `wrangler.toml` debe coincidir exactamente
con lo que lee el código (`env.HASH_KV`, `env.MI_KV`, etc.); el `binding`
sugerido por Wrangler puede no ser el que usa tu `worker.js`.

## 4. Crear `wrangler.toml`

```toml
name = "<nombre-del-worker>"
main = "worker.js"
compatibility_date = "2026-11-01"

[[kv_namespaces]]
binding = "HASH_KV"
id = "PEGA_AQUI_EL_ID_DEL_PASO_3"
```

- `name` define la URL `https://<name>.<subdominio>.workers.dev`.
- Si el código no usa KV, omite el bloque `[[kv_namespaces]]`.
- Para desactivar la URL pública de `workers.dev`, agrega `workers_dev = false`.
- `compatibility_date` elige una fecha reciente (idealmente la de hoy o el
  inicio del proyecto); no uses una fecha futura.
- Si tienes varias cuentas, puedes fijar `account_id = "..."` en el TOML
  (lo imprime `wrangler whoami`) además de `CLOUDFLARE_ACCOUNT_ID`.

## 5. Guardar el secreto

Genera el token y guárdalo como secret (cifrado, no va al repo). El nombre del
secret debe coincidir con lo que lee el código (`ADMIN_TOKEN`, `API_KEY`, etc.):

```bash
TOKEN=$(openssl rand -hex 24)
echo "$TOKEN" | npx wrangler secret put ADMIN_TOKEN
echo "$TOKEN"   # guárdalo en tu gestor de contraseñas
```

- `echo | wrangler secret put NOMBRE` es la forma no interactiva.
- Si el Worker aún no existe, Wrangler puede ofrecer crearlo; si el comando
  falla, despliega primero con `wrangler deploy` y repite el `secret put`.
- Nunca escribas el token en `wrangler.toml` ni en el código.
- Para local, usa `.dev.vars` (gitignored):

  ```
  ADMIN_TOKEN=tu_token
  ```

## 6. Desplegar

```bash
npx wrangler deploy
```

La salida muestra la URL pública y el `Version ID`. Si el proyecto tiene
`package.json` con `"type": "module"`, no interfiere.

## 7. Verificar en producción

Las rutas y headers dependen de tu código. El patrón es:

```bash
BASE="https://<name>.<subdominio>.workers.dev"
TOKEN="tu_token"

# Ajusta ruta y header a los de tu worker
curl -s -H "x-admin-token: $TOKEN" "$BASE/health"
```

Comprueba que las rutas protegidas devuelvan `401` sin token y el JSON
esperado con token. Si tu worker usa otro header (`Authorization`, `x-api-key`)
o query (`?token=`), usa ese.

## Ejemplo real: worker de hash, redirección y panel

Este patrón es el del worker `mpa`:

| Ruta | Método | Uso |
|---|---|---|
| `/` | GET | Valida `?h=`, detecta bot y país, redirige |
| `/get-hash` | GET | JSON con hash activo y link para compartir |
| `/admin` | GET | Panel HTML (hash + destinos de redirección) |
| `/admin/hash` | GET/POST | API JSON del hash |
| `/admin/config` | GET/POST | API JSON de destinos (`urlAppDestino`, `urlPagosOficial`) |

El estado vive en KV (`active_hash`, `active_config`). Si no hay config, el
código usa sus valores por defecto. El flujo de despliegue es idéntico al de
arriba: login, KV, `wrangler.toml` con binding `HASH_KV`, secret
`ADMIN_TOKEN`, deploy y verificación.

## Errores comunes

| Síntoma | Causa / solución |
|---|---|
| `wrangler login` insiste en abrir navegador | Usa `--browser false` (o `--device` en remoto). |
| El deploy va a la cuenta equivocada | `wrangler whoami`; define `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`. |
| `Error: No binding named HASH_KV` | El `binding` del `wrangler.toml` no coincide con `env.*` del código. |
| `401 No autorizado` | Falta el secret o el header/query token no coincide. |
| El callback de login no llega | Puerto `8976` ocupado o inaccesible: usa `--device` o `--callback-port`. |
| KV local vacío en `wrangler dev` | Es una simulación; usa `wrangler dev --remote` para el KV real. |
| `command not found: wrangler` | Usa `npx wrangler ...`. |

## No commitear

- `.dev.vars` (tokens locales).
- `.wrangler/` (estado local).
- Cualquier `*.token` o archivo con secretos.

## Instalar esta skill con agentctl

```bash
agentctl add cloudflare-worker-nueva-cuenta -t opencode   # o -t claude-code,codex
```
