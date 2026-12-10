---
name: new-app
description: Úsala cuando el usuario quiera crear un proyecto Next.js desde cero, inicializar un repo nuevo, o pedir el scaffold inicial de una app Next.js con estructura de carpetas y helper de clases de Tailwind.
---

# new-app — Scaffold de proyecto Next.js

Creá un proyecto Next.js nuevo en el directorio actual, siguiendo los pasos en
orden. No improvises opciones: usá exactamente los comandos y las estructuras
de abajo.

## 1. Precondiciones

- Verificá que `pnpm` esté instalado (`pnpm --version`). Si no está, avisá al
  usuario y frená.
- El directorio actual debe estar vacío (o contener solo un repo git vacío con
  `.git`). Si hay archivos, avisá al usuario y frená: `create-next-app` no
  sobrescribe un directorio con contenido.

## 2. Crear el proyecto

Ejecutá exactamente:

```
pnpm create next-app@latest . --ts --tailwind --app --eslint --empty --import-alias "@/*" --use-pnpm --src-dir
```

- El `.` es a propósito: el proyecto se crea en el directorio actual.
- Si `create-next-app` intenta preguntar algo interactivamente, respondé con el
  default que corresponda a las opciones ya fijadas por los flags. No cambies
  ninguna opción ya definida.
- No modifiques los archivos generados (`package.json`, `tsconfig.json`,
  config, contenido de `src/app`) salvo que sea imprescindible.

## 3. Elegir estructura de carpetas

Preguntá al usuario con la tool `question` qué estructura de carpetas quiere
crear dentro de `src/`. Ofrecé exactamente estas 3 opciones (con su
descripción):

**A) Por tipo** — carpetas por tipo de archivo:

```
src/
  app/          # router (lo genera create-next-app)
  components/
  hooks/
  lib/
  providers/
  services/
  types/
  constants/
```

**B) Por feature y tipo** — cada feature agrupa sus capas:

```
src/
  app/            # router delgado
  shared/
    components/
    hooks/
    lib/
    types/
  features/       # ej: features/auth/{components,hooks,api,lib,types}
```

**C) Screaming architecture** — dominios de negocio en `modules/`:

```
src/
  app/            # routing delgado
  core/
    components/
    lib/
    types/
  modules/        # ej: modules/auth/, modules/billing/
```

## 4. Crear la estructura elegida

Creá las carpetas según la opción que eligió el usuario, bajo `src/` y sin
tocar el contenido de `src/app`:

- **A (por tipo):** `components/`, `hooks/`, `lib/`, `providers/`,
  `services/`, `types/`, `constants/` dentro de `src/`.
- **B (feature y tipo):** `src/shared/` con `components/`, `hooks/`, `lib/`,
  `types/`; y `src/features/`.
- **C (screaming):** `src/core/` con `components/`, `lib/`, `types/`; y
  `src/modules/`.

Reglas:

- En cada carpeta hoja agregá un archivo `.gitkeep` vacío para que git conserve
  la estructura (tanto `features/` como `modules/` llevan `.gitkeep`).
- No crees features ni dominios reales: no se conoce el negocio todavía. El
  contenedor queda listo para que el usuario agregue el primero.

## 5. Instalar librerías de merge de clases de Tailwind

Ejecutá exactamente:

```
pnpm add clsx tailwind-merge class-variance-authority
```

Después creá el helper `cn` en la carpeta `lib` de la estructura elegida:

- **A:** `src/lib/utils.ts`
- **B:** `src/shared/lib/utils.ts`
- **C:** `src/core/lib/utils.ts`

Contenido exacto:

```ts
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

- No agregues nada más al archivo ni cambies el nombre de la función: `cn` es
  el punto de entrada para combinar clases y resolver conflictos de Tailwind.
- `class-variance-authority` queda instalada para definir variantes de
  componentes (`cva`), no requiere configuración adicional.
- Si la carpeta `lib` de la opción elegida ya existe con contenido, no lo
  pises: agregá `utils.ts` al lado.

## 6. Git

- Si el directorio todavía no es un repositorio git, inicializalo: `git init`.
- **NO crees ningún commit** — ni inicial ni posterior. El repo queda
  inicializado con todo sin commitear.

## 7. Cierre

- Mostrá un resumen breve: estructura creada, librerías de clases instaladas
  (`cn` en la ruta correspondiente), que el repo git quedó inicializado sin
  commit inicial, y cómo levantar el proyecto (`pnpm dev`).
