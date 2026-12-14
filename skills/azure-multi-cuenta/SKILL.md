---
name: azure-multi-cuenta
description: Úsala cuando despliegues un proyecto en Azure en una o varias cuentas o suscripciones, cuando necesites elegir y verificar la cuenta y sesión correctas antes de correr azd, az o terraform, o cuando quieras aplicar las skills oficiales de Microsoft (azure-prepare, azure-validate, azure-deploy) sin desplegar en la cuenta equivocada.
---

# Azure multi-cuenta con las skills oficiales de Microsoft

## Principio

Dos decisiones separadas:

- **DÓNDE se despliega** (cuenta, suscripción, tenant, usuario, alias de sesión):
  lo decide **esta skill**.
- **CÓMO se despliega** (checklist, receta, manejo de errores, verificación de
  endpoints): lo decide **azure-deploy**. Lo que depende de la suscripción
  (permisos, cuotas, RBAC) lo decide **azure-validate**, y la preparación
  inicial del proyecto **azure-prepare**.

Además, toda interacción con Azure pasa por el wrapper `AZ`, que elige la
sesión de la cuenta:

- `AZ run <alias> ...` → ejecuta `az`, `azd` o `terraform` con la sesión de
  `<alias>`.
- `AZ bg <alias> deploy ...` → lo mismo para comandos largos, en segundo plano.

Nunca ejecutes `azd`, `az` ni `terraform` directo (usan la sesión global) ni
ninguna herramienta MCP que **escriba** en Azure (usa la sesión del servidor
MCP, no la de la cuenta).

## Con las skills oficiales de Microsoft (azure-prepare / azure-validate / azure-deploy)

Esta skill decide DÓNDE se despliega (cuenta, sesión, verificación de identidad).
azure-deploy decide CÓMO (checklist, receta, manejo de errores, verificación de endpoints).

1. Prepara una vez por proyecto con azure-prepare.
2. Para cada cuenta, sigue el flujo "desplegar" de esta skill. En el paso 4b aplica
   los pasos de azure-deploy (y de azure-validate si depende de la suscripción:
   permisos, cuotas, RBAC) con estas condiciones:
   - Todo comando `azd`, `az` o `terraform` se ejecuta con `AZ run <alias> ...`
     (o `AZ bg <alias> deploy ...` si es largo).
   - NO uses la herramienta MCP de azd ni ninguna herramienta MCP que escriba:
     esas usan la sesión del servidor MCP, no la de la cuenta.
     Las de solo lectura sí, pero confirma antes que el servidor apunta a esta cuenta.
   - El checklist previo y la verificación de roles se repiten en cada cuenta.
3. Una confirmación de acción destructiva que pida azure-deploy vale solo para la
   cuenta en curso; para la siguiente, vuelve a preguntar.

## Flujo "desplegar" (se repite por cada cuenta)

### 1. Identificar la cuenta objetivo

Pregunta o confirma con el usuario a qué **alias** de `AZ` y a qué cuenta o
suscripción corresponde este despliegue. Si hay una sola cuenta, igual
identifica el alias. No asumas que el alias activo o el último usado es el
correcto.

### 2. Verificar sesión e identidad

Comprueba que el alias existe y que la sesión apunta a la cuenta esperada:

```bash
AZ run <alias> az account show \
  --query '{name:name, id:id, tenantId:tenantId, user:user.name}' -o json
```

La salida debe coincidir con la cuenta/suscripción/tenant acordados. Si el
alias falla, la sesión expiró o los datos no coinciden: **detente** y resuelve
el login/alias antes de seguir. No hay deploy "provisional" con otra sesión.

### 3. Checklist previo (se repite en cada cuenta)

Antes de desplegar, revisa en esta cuenta:

- Suscripción y tenant confirmados en el paso 2.
- Herramientas disponibles en la sesión: `AZ run <alias> az version`,
  `AZ run <alias> azd version` (si aplica), `AZ run <alias> terraform version`
  (si aplica).
- Proveedores de recursos requeridos registrados (`az provider show -n ...`).
- Cuotas y regiones disponibles para los recursos del proyecto.
- Roles/RBAC que la receta de azure-deploy/azure-validate exijan para el
  usuario o service principal de esta cuenta (por ejemplo con
  `AZ run <alias> az role assignment list ...`).
- Si el proyecto usa `azd`: el entorno de azd elegido para esta cuenta.

Nada de esto se hereda de la cuenta anterior: cada cuenta tiene su propia
suscripción, cuotas, proveedores y permisos.

### 4. Desplegar

a. **Validar lo que depende de la suscripción** con `azure-validate`, por
   esta cuenta: permisos, cuotas, RBAC, proveedores. Cada comando de
   validación también va con `AZ run <alias> ...`. Si algo falta, corrige en
   esta cuenta antes de seguir (o pregunta al usuario si requiere un cambio
   de permisos/cuota).

b. **Aplicar los pasos de `azure-deploy`** (checklist, receta, manejo de
   errores, verificación de endpoints) con estas condiciones:

   - Todo comando `azd`, `az` o `terraform` se ejecuta con
     `AZ run <alias> ...`; si es largo (provision, `azd up`, `terraform apply`),
     usa `AZ bg <alias> deploy ...` y luego revisa el log/estado.
   - NO uses la herramienta MCP de azd ni ninguna herramienta MCP que escriba:
     esas usan la sesión del servidor MCP, no la de la cuenta. Las de solo
     lectura sí, pero confirma antes que el servidor apunta a esta cuenta
     (misma suscripción/tenant que el paso 2).
   - Si azure-deploy pide una confirmación de acción destructiva, esa
     confirmación vale **solo para la cuenta en curso**: pregúntale al usuario
     una vez para esta cuenta. Para la siguiente cuenta, vuelve a preguntar.
   - Los errores se manejan con la guía de azure-deploy; cualquier comando de
     remediación que toque Azure también va con `AZ run <alias> ...`.

### 5. Verificar y registrar

- Ejecuta la verificación de endpoints de `azure-deploy` contra los recursos
  de esta cuenta.
- Confirma de nuevo la identidad usada
  (`AZ run <alias> az account show ...`) y anota alias, suscripción/tenant,
  resultados y URLs.
- Si la verificación falla, no pases a la siguiente cuenta: resuelve o reporta.

### 6. Siguiente cuenta

Vuelve al paso 1 con la nueva cuenta. Repite identidad, checklist previo,
validación, deploy, confirmaciones destructivas y verificación. No reutilices
sesiones, entornos de azd, aprobaciones ni resultados de la cuenta anterior.

## Una vez por proyecto: azure-prepare

La preparación del proyecto (estructura de infraestructura, IaC, `azure.yaml`,
nombres de recursos, etc.) se hace **una sola vez** con `azure-prepare`, antes
del flujo "desplegar". No la repitas por cuenta salvo que cambie el proyecto o
la receta lo exija. Si `azure-prepare` genera comandos que tocan Azure,
ejecútalos también con `AZ run <alias> ...`.

## Qué decide cada pieza

| Pieza | Decide | Cuándo |
|---|---|---|
| `azure-prepare` | Preparación del proyecto (infra, IaC, `azure.yaml`) | Una vez por proyecto |
| `azure-validate` | Validaciones dependientes de la suscripción (permisos, cuotas, RBAC) | Cada cuenta (paso 4a) |
| `azure-deploy` | Cómo desplegar: checklist, receta, errores, endpoints | Cada cuenta (paso 4b) |
| Esta skill + `AZ` | Dónde: alias, sesión, identidad, cuenta | Cada cuenta (pasos 1-3 y 5-6) |

## Errores comunes

| Síntoma | Causa / solución |
|---|---|
| El deploy cae en una suscripción que no es la acordada | Faltó `AZ run <alias>` o el alias apunta a otra cuenta. Verifica con `az account show` vía `AZ run <alias>` y no sigas. |
| `azd`/MCP despliega en otra cuenta | El MCP usa la sesión del servidor. No uses MCP de escritura; las de solo lectura solo tras confirmar suscripción/tenant. |
| `azd`/`az`/`terraform` pide login o usa otra sesión | Se ejecutó sin `AZ run <alias>`. Repite el comando con el wrapper. |
| Comando de provisionamiento corta por timeout | Usa `AZ bg <alias> deploy ...` y revisa el log/estado. |
| La validación de permisos/cuotas pasa en una cuenta y falla en otra | El checklist previo y `azure-validate` se repiten en cada cuenta. |
| azure-deploy pide confirmar una acción destructiva para la cuenta B y ya la habías aprobado para A | La aprobación es por cuenta: vuelve a preguntar. |
| El entorno de azd conserva valores de la cuenta anterior | Selecciona/crea un entorno de azd para la cuenta en curso antes de desplegar. |

## Instalar esta skill con agentctl

```bash
agentctl add azure-multi-cuenta -t opencode      # o -t claude-code,codex
```
