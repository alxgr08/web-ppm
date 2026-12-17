# PPM · Gestión de portafolio de proyectos

**[Ver la app en vivo →](https://main.d1x0c0t0mq8zy7.amplifyapp.com)**

Cuando una empresa lleva muchos proyectos a la vez, las preguntas importantes son siempre las mismas: *¿cómo vamos?, ¿qué proyecto conviene aprobar ahora?, ¿quién está sobrecargado?, ¿en qué se está yendo el presupuesto?* Esta aplicación junta todo eso en un solo lugar.

Es la parte visual (frontend) de un sistema de gestión de portafolio de proyectos que construimos en equipo en un curso de computación en la nube en **UTEC**. Yo me encargué de esta web.

## Qué se puede hacer

| Pantalla | Para qué sirve |
|---|---|
| **Inicio de sesión** | Entrar eligiendo la empresa; cada una ve solo sus propios datos. |
| **Dashboard ejecutivo** | Ver de un vistazo el estado general del portafolio. |
| **Admisión** | Revisar los proyectos propuestos, ordenados por prioridad, y ver si hay capacidad para aceptarlos. |
| **Proyectos** | Buscar y filtrar todos los proyectos. |
| **Detalle de proyecto** | Seguir tareas, presupuesto e historial de cambios. |
| **Kanban** | Mover proyectos entre estados arrastrándolos. |
| **Carga de trabajo** | Ver qué tan ocupada está cada persona del equipo. |

## Lo más interesante

El sistema está dividido en varios servicios independientes que se comunican por eventos. Por ejemplo, al marcar una tarea como completada, la web solo avisa al servicio de tareas; el avance del proyecto se recalcula solo en otro servicio y la pantalla se actualiza sola. Es una forma de construir software que escala bien y en la que cada pieza puede fallar sin tumbar a las demás.

También se puede trabajar en la web con **datos de prueba**, sin esperar a que el backend esté listo, y cambiar a los datos reales con una sola variable.

## Hecho con

Next.js · TypeScript · Tailwind CSS · desplegado en AWS Amplify · consume 6 microservicios en AWS.

<details>
<summary><b>Para desarrolladores: arrancar, API y despliegue</b></summary>

### Arrancar

```bash
npm install
cp .env.local.example .env.local   # y pon las URLs reales
npm run dev
```

### Trabajar sin esperar al backend

```bash
# en .env.local
NEXT_PUBLIC_USAR_MOCKS=true
```

`lib/mock.ts` devuelve datos con **la misma forma** que la API. Las pantallas
se construyen y se revisan antes de que los microservicios estén desplegados;
cuando lo estén, se pone en `false` y nada más cambia.

### Cómo hablan las pantallas con el backend

`lib/api.ts` es el único cliente HTTP. Los 6 microservicios responden igual:

```ts
{ ok: true,  datos: T, meta?: {...} }
{ ok: false, error: { codigo, mensaje } }
```

Tres cosas que hace el cliente y conviene saber:

1. **El token va en `Authorization: Bearer`** en toda llamada. El `tenant_id`
   está **dentro del token** — nunca se manda en el body ni en la URL.
2. **Un 401 cierra la sesión y vuelve al login.** Los tokens duran 12 horas; sin
   esto, al vencer quedaría una pantalla llena de errores raros.
3. **Un fallo de red da un mensaje útil** ("revisa que esté desplegado y que el
   CORS permita este origen") en vez de un `TypeError: Failed to fetch`.

### El momento clave de la demo

En `/proyectos/{id}`, el botón **Completar** llama **solo a ms-tareas**. El
avance del proyecto que se ve arriba lo recalcula **ms-portafolios** al recibir
`tarea.completada` por SQS. La pantalla espera un momento, recarga, y el
porcentaje ya cambió:

> *El avance pasó de 40.0% a 60.0% (3 de 5 tareas). El frontend nunca llamó a
> ms-portafolios.*

Eso es lo que demuestra que el sistema es event-driven y no un monolito
repartido.

### Desplegar en Amplify

**URL en producción:** https://main.d1x0c0t0mq8zy7.amplifyapp.com

#### Por qué es un sitio estático

`output: "export"`. Todas las pantallas son `"use client"` y los datos llegan
de las APIs en tiempo de ejecución, así que no hay nada que renderizar en
servidor. Amplify lo sirve sin cómputo: más barato, más rápido, y permite
desplegar por CLI sin conectar GitHub.

Por eso el detalle de proyecto es `/proyecto?id=N` y no `/proyectos/[id]`: una
ruta dinámica obligaría a Next a conocer todos los ids en tiempo de build.

#### Opción A — despliegue manual por CLI (la que se usó)

```bash
npm run build                       # genera out/
cd out && zip -qr ../web.zip . && cd ..

APP=<app-id>
D=$(aws amplify create-deployment --app-id $APP --branch-name main --output json)
curl -X PUT -T web.zip -H "Content-Type: application/zip" \
  "$(echo $D | jq -r .zipUploadUrl)"
aws amplify start-deployment --app-id $APP --branch-name main \
  --job-id "$(echo $D | jq -r .jobId)"
```

No requiere autorizar GitHub en Amplify.

#### Opción B — conectado a GitHub

Consola de Amplify → *Host a web app* → GitHub → `web-ppm` → `main`.
`amplify.yml` ya está en el repo (`baseDirectory: out`). Hay que poner las 7
variables `NEXT_PUBLIC_*` en *App settings → Environment variables*: se
incrustan en tiempo de build, no se leen en ejecución.

### Verificado

- `npx tsc --noEmit` sin errores
- `npm run build` compila las 8 rutas
- Las 6 pantallas probadas en el navegador con datos simulados

### Documentación

- [Propuesta funcional](https://github.com/ppm-cloud-utec/infra-compartida/blob/main/docs/propuesta.md) — de dónde salen estas pantallas
- [Arquitectura general](https://github.com/ppm-cloud-utec/infra-compartida/blob/main/docs/arquitectura.md)

</details>
