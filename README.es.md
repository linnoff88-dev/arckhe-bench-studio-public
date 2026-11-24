<div align="center">

# Bench Studio

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

### Deja de alquilar la interfaz. Haz tuya la capa creativa.

Un estudio creativo local primero para imÃ¡genes, videos, sitios web, PDFs con diseÃ±o y flujos de trabajo con agentes de IA.

[![MIT License](https://img.shields.io/badge/license-MIT-6D7CFF.svg)](LICENSE)
![Node 22.5+](https://img.shields.io/badge/node-22.5%2B-171A21.svg)
![37 model routes](https://img.shields.io/badge/model_routes-37-6D7CFF.svg)
![MCP ready](https://img.shields.io/badge/MCP-ready-171A21.svg)

**[Inicio rÃ¡pido](#run-it-in-three-minutes)** Â· **[CÃ³mo funciona](#the-system-in-30-seconds)** Â· **[Conectar un agente](#use-it-from-claude-codex-or-cursor)** Â· **[Seguridad](SECURITY.md)**

</div>

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

![Bench Studio model catalog](docs/bench-studio-models.png)

Bench Studio reÃºne **37 rutas seleccionadas para imÃ¡genes y videos**, refinamiento de prompts,
controles adaptados a las capacidades, custodia local de archivos y un registro transparente de costos
en una sola interfaz. Claude, Codex, Cursor
y otros clientes compatibles tambiÃ©n pueden acceder al mismo sistema a travÃ©s de MCP.

Tus claves permanecen en el servidor de tu mÃ¡quina. Puedes editar tus prompts antes de
gastar. Tus resultados se duplican localmente. Tus costos se registran en unidades reales
en lugar de desaparecer en crÃ©ditos misteriosos.

> [!NOTE]
> Esta es la distribuciÃ³n pÃºblica depurada. No incluye historial de generaciÃ³n,
> cargas, base de datos privada, rutas personales, credenciales ni artefactos
> de compilaciÃ³n locales. Tu archivo comienza vacÃ­o.

## Por quÃ© existe

La mayorÃ­a de los productos de IA creativa combinan cinco componentes Ãºtiles â€”acceso a modelos, mejora de prompts, enrutamiento, almacenamiento y facturaciÃ³nâ€” y luego ocultan las conexiones detrÃ¡s de un plan mensual.
Bench mantiene la comodidad y permite inspeccionar cada conexiÃ³n.

| En lugar deâ€¦ | Bench te ofreceâ€¦ |
| --- | --- |
| La hoja de ruta de modelos de un proveedor | Un registro seleccionado que puedes ampliar o reemplazar |
| Una caja de carga genÃ©rica | Controles derivados de las entradas que acepta cada endpoint |
| Una reescritura invisible del prompt | Un borrador editable y especÃ­fico para el modelo antes del envÃ­o |
| CrÃ©ditos abstractos | Una estimaciÃ³n previa y metadatos del gasto registrado |
| Resultados atrapados en la galerÃ­a de una cuenta | Archivos duplicados localmente y metadatos duraderos |
| Un flujo de trabajo limitado a la interfaz | Las mismas capacidades a travÃ©s de la interfaz y MCP |
| Esperar la siguiente funciÃ³n | CÃ³digo fuente que puedes inspeccionar, cambiar y ampliar |

Bench **no** es dueÃ±o de los modelos subyacentes. Te da el control de la capa portÃ¡til que conecta tus ideas, herramientas, proveedores, archivos y costos.

## EjecÃºtalo en tres minutos

### Lo que necesitas

- Node.js **22.5+**; se recomienda Node 24 porque Bench usa `node:sqlite`.
- npm.
- Una clave de API de [fal.ai](https://fal.ai/) para generar imÃ¡genes y videos.
- Google Chrome para imprimir PDFs y hacer una revisiÃ³n visual previa.
- Opcional: una clave de API de Google para refinar prompts.
- Opcional: una instalaciÃ³n de Codex con sesiÃ³n iniciada para crear sitios web y documentos.

### 1. Clona e instala

```bash
git clone https://github.com/promptadvisers/bench-studio-public.git
cd bench-studio-public
npm install
```

### 2. AÃ±ade credenciales del lado del servidor

Bench lee las credenciales desde `~/.env`. Nunca pongas claves de proveedores en variables de Vite ni las confirmes en el repositorio.

```dotenv
FAL_KEY=<your-fal-key>
GOOGLE_API_KEY=<your-optional-google-key>
```

`FAL_KEY` es obligatorio para generar contenido multimedia. Sin `GOOGLE_API_KEY`, Bench
sigue funcionando y envÃ­a tu prompt original sin refinarlo.

### 3. Inicia el estudio

```bash
npm run dev
```

Abre **[http://localhost:5200](http://localhost:5200)**.

| Servicio | DirecciÃ³n |
| --- | --- |
| Studio | `http://localhost:5200` |
| API local | `http://localhost:8787` |
| Resumen de estado y capacidades | `http://localhost:8787/api/health` |

Si alguno de los puertos estÃ¡ ocupado:

```bash
PORT=8790 BENCH_API_PORT=8790 BENCH_WEB_PORT=5201 npm run dev
```

## QuÃ© puedes crear

| Espacio de trabajo | QuÃ© ofrece |
| --- | --- |
| **Create** | ImÃ¡genes y videos con referencias adaptadas al modelo, controles, borradores de prompts editables, cotizaciones, progreso y resultados integrados. |
| **Model catalog** | Rutas seleccionadas de texto a imagen, ediciÃ³n de imÃ¡genes, texto a video, imagen a video y video de referencia. |
| **Results** | Un archivo local con el prompt enviado, el modelo, la URL del proveedor, el archivo local y el costo registrado. |
| **Websites** | Sitios estÃ¡ticos originales con cÃ³digo fuente editable, una vista previa local y un paquete descargable. |
| **Documents** | PDFs con diseÃ±o, basados en HTML editable, impresiÃ³n con Chromium y revisiÃ³n previa de desbordamiento. |
| **Connect** | ConfiguraciÃ³n de MCP adaptada a la mÃ¡quina y una skill portÃ¡til para agentes compatibles. |

![Bench Studio create workspace](docs/bench-studio-create.png)

## El sistema en 30 segundos

```mermaid
flowchart LR
    Idea["Tu idea"] --> Client{"Â¿CÃ³mo quieres trabajar?"}
    Client -->|Crear manualmente| UI["Estudio React"]
    Client -->|Delegar a un agente| MCP["Servidor MCP"]

    UI --> API["API solo para loopback"]
    MCP --> API

    API --> Prompt["Refinamiento de prompts editable"]
    API --> Router["Enrutador adaptado a las capacidades"]
    API --> Quote["Motor de cotizaciÃ³n y precios"]

    Prompt --> Router
    Router --> Fal["API de modelos de fal.ai"]
    Fal --> Mirror["Copia local de archivos multimedia"]

    API --> Projects["Ejecutor de sitios web y PDFs"]
    Projects --> Archive["CÃ³digo fuente de proyectos inspeccionable"]

    Quote --> Ledger[("Registro local SQLite")]
    Mirror --> Ledger
    Archive --> Ledger
```

El navegador nunca recibe secretos de proveedores. Se comunica con un servicio local que
valida las cargas especÃ­ficas de cada modelo, administra las credenciales, transmite el progreso, duplica
los artefactos y registra metadatos duraderos.

## Elige la estrategia de conexiÃ³n adecuada

Bench usa un agregador porque un Ãºnico modelo de autenticaciÃ³n y cola es la forma
prÃ¡ctica de admitir un catÃ¡logo amplio e intercambiable. No es la
Ãºnica arquitectura vÃ¡lida.

```mermaid
flowchart TB
    Need{"Â¿QuÃ© necesitas realmente?"}
    Need -->|Un modelo estable| Direct["Usa su API oficial"]
    Need -->|Muchos modelos intercambiables| Bench["Usa Bench + un agregador"]

    Direct --> D1["Posiblemente, el menor precio por ruta"]
    Direct --> D2["Una integraciÃ³n por proveedor"]
    Direct --> D3["Ideal para un flujo de trabajo especÃ­fico"]

    Bench --> B1["Un solo modelo de autenticaciÃ³n y cola"]
    Bench --> B2["Controles y registros coherentes"]
    Bench --> B3["Ideal para un estudio flexible"]
```

Un agregador no siempre es la opciÃ³n mÃ¡s barata. Bench hace explÃ­cito ese costo de conveniencia en vez de llamarlo Â«recargo ceroÂ».

## Una solicitud, de la idea al comprobante

```mermaid
sequenceDiagram
    participant U as Usuario o agente
    participant B as Bench
    participant R as Enrutador de capacidades
    participant F as fal.ai
    participant L as Archivo local

    U->>B: Describe el resultado
    B->>R: Selecciona un modelo e inspecciona las entradas aceptadas
    R-->>B: Controles, lÃ­mites y unidad de precio
    B-->>U: Prompt editable y estimaciÃ³n previa
    U->>B: Aprueba la generaciÃ³n
    B->>F: Carga validada y especÃ­fica del modelo
    F-->>B: Progreso de la cola y URL del resultado
    B->>L: Duplica los archivos multimedia y guarda los metadatos
    B-->>U: Resultado local, resultado del proveedor y costo registrado
```

Bench registra lo que se enviÃ³. Nunca afirma que una referencia adjunta influyÃ³ en un resultado solo porque una API aceptÃ³ el campo; la fidelidad creativa aÃºn requiere revisiÃ³n humana.

## Inteligencia sobre los modelos, no un menÃº desplegable lleno de URLs

Cada endpoint tiene supuestos distintos. Algunos aceptan una imagen, otros aceptan
una lista, algunos requieren un fotograma inicial y otros no aceptan referencias. Bench mantiene el descubrimiento separado de la admisiÃ³n para producciÃ³n:

```mermaid
flowchart LR
    Catalog["CatÃ¡logo en vivo del proveedor"] --> Discover["InstantÃ¡nea de descubrimiento"]
    Discover --> Evidence["Evidencia de esquemas y precios"]
    Evidence --> Review{"Â¿Es seguro para producciÃ³n?"}
    Review -->|TodavÃ­a no| Observe["Mantenerlo observable"]
    Review -->|SÃ­| Registry["Registro seleccionado"]
    Registry --> UI["Controles de interfaz pertinentes"]
    Registry --> MCP["Entradas MCP validadas"]
```

Esto evita que un modelo reciÃ©n publicado, renombrado o con especificaciones incompletas interrumpa silenciosamente un flujo de trabajo de pago.

## El refinamiento de prompts permanece visible

1. Escribe una solicitud creativa normal.
2. Bench aÃ±ade la estructura que probablemente entenderÃ¡ el modelo seleccionado.
3. Revisa el prompt reescrito como borrador editable.
4. CÃ¡mbialo o rechÃ¡zalo antes de gastar nada.
5. Guarda el prompt final enviado junto con el resultado.

Si no hay una clave de Google configurada, el prompt original se envÃ­a sin cambios
y la interfaz informa que el refinamiento estÃ¡ desactivado.

## Transparencia de costos sin cÃ¡lculos publicitarios

Antes del envÃ­o, Bench estima el costo a partir de la unidad de precio del modelo y los
parÃ¡metros solicitados. Al finalizar, registra el monto facturado cuando el proveedor expone suficientes datos del comprobante.

```mermaid
flowchart LR
    Params["Modelo + duraciÃ³n + resoluciÃ³n + cantidad"] --> Estimate["EstimaciÃ³n previa"]
    Estimate --> Approval["AprobaciÃ³n explÃ­cita"]
    Approval --> Run["EjecuciÃ³n del proveedor"]
    Run --> Record["Costo registrado + nivel de confianza"]
```

Los precios cambian. Las estimaciones no son garantÃ­as. Bench distingue entre valores estimados,
medidos y registrados, en vez de presentar los tres como si fueran el mismo dato.

## Los lÃ­mites de tus datos locales

El repositorio comienza sin directorio `data/`. Bench lo crea en la primera ejecuciÃ³n:

```text
data/
â”œâ”€â”€ bench.db              # generaciones, recursos, gastos y proyectos
â”œâ”€â”€ inputs/               # cargas duplicadas localmente
â”œâ”€â”€ outputs/              # generaciones duplicadas localmente
â”œâ”€â”€ previews/             # carteles locales de video
â””â”€â”€ projects/             # archivos fuente de sitios web y documentos
```

Git ignora todo el directorio. Al eliminar un resultado, se borran su registro en la base de datos local y sus archivos duplicados. Esto no significa que se eliminen las copias que conserve un proveedor externo de modelos.

```mermaid
flowchart LR
    Browser["Interfaz del navegador\nsin claves de proveedores"] --> Local["API loopback\nclaves + validaciÃ³n"]
    Agent["Cliente MCP local"] --> Local
    Local --> Provider["Proveedor externo de modelos"]
    Local --> Disk["SQLite local + archivos"]
```

## Ãšsalo desde Claude, Codex o Cursor

Inicia Bench, abre **Connect**, elige tu cliente y copia la configuraciÃ³n generada. Bench inserta la ruta absoluta correcta para la mÃ¡quina actual;
el repositorio no incluye el directorio personal de ningÃºn usuario.

El servidor MCP ofrece once herramientas especÃ­ficas para:

- descubrir modelos e inspeccionar contratos de capacidades;
- cargar archivos multimedia locales de referencia;
- generar imÃ¡genes y videos;
- consultar resultados, vistas previas y gastos;
- crear y consultar proyectos de sitios web o documentos;
- recuperar artefactos de proyectos locales.

La skill incluida en `integrations/skills/bench-studio/` ofrece criterios y orientaciÃ³n para los flujos de trabajo. MCP proporciona la capa de ejecuciÃ³n en vivo.

## Mapa del proyecto

```text
bench-studio-public/
â”œâ”€â”€ src/                     # Interfaz React
â”œâ”€â”€ server/
â”‚   â”œâ”€â”€ server.mjs           # API loopback y orquestaciÃ³n
â”‚   â”œâ”€â”€ mcp.mjs              # Servidor MCP por stdio
â”‚   â”œâ”€â”€ registry.json        # Lista de modelos seleccionados para producciÃ³n
â”‚   â”œâ”€â”€ capabilities.json    # Contratos de entradas aceptadas
â”‚   â”œâ”€â”€ profiles/            # Inteligencia sobre prompts y precios
â”‚   â””â”€â”€ mcp-app/             # Interfaz MCP integrada
â”œâ”€â”€ integrations/
â”‚   â”œâ”€â”€ skills/bench-studio/ # Skill portÃ¡til de flujo de trabajo para agentes
â”‚   â””â”€â”€ macos/               # Plantillas opcionales de launch-agent
â”œâ”€â”€ tests/                   # Contratos, persistencia, API, accesibilidad y E2E
â”œâ”€â”€ docs/                    # Recursos multimedia del README pÃºblico
â”œâ”€â”€ .env.example             # Solo valores de marcador
â””â”€â”€ package.json
```

## Comandos Ãºtiles

| Comando | PropÃ³sito |
| --- | --- |
| `npm run dev` | Iniciar la API local y la interfaz web. |
| `npm run build` | Compilar la aplicaciÃ³n web para producciÃ³n. |
| `npm run registry` | Reconstruir el registro seleccionado de modelos. |
| `npm run capabilities` | Reconstruir el manifiesto de capacidades. |
| `npm run catalog:sync` | Actualizar la informaciÃ³n del catÃ¡logo del proveedor y la evidencia de precios. |
| `npm run mcp` | Iniciar el servidor MCP por stdio. |
| `npm run test:contracts` | Ejecutar pruebas de API, persistencia y contratos de modelos. |
| `npm run test:mcp` | Probar el descubrimiento de MCP y el comportamiento multimedia. |
| `npm run test:e2e` | Ejecutar recorridos del navegador y verificaciones de accesibilidad. |
| `npm run test:release` | Ejecutar toda la validaciÃ³n de la versiÃ³n. |

## Seguridad y privacidad

- La API se enlaza a loopback de forma predeterminada. No la expongas pÃºblicamente sin autenticaciÃ³n y un modelo de amenazas deliberado.
- Las claves se leen del lado del servidor desde `~/.env` y nunca se devuelven a la interfaz.
- `.env*` estÃ¡ ignorado, excepto `.env.example`, que solo contiene valores de marcador.
- Se ignoran los datos locales, informes, compilaciones generadas, resultados de pruebas y traspasos.
- Un proveedor externo puede conservar los archivos multimedia generados segÃºn sus tÃ©rminos.
- La creaciÃ³n de sitios web y documentos puede invocar un agente de programaciÃ³n autenticado localmente. Revisa el cÃ³digo fuente generado antes de publicarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir el servicio.

## LÃ­mites claros

- Bench es una herramienta local para un solo usuario, no un producto SaaS alojado para varios clientes.
- El registro se selecciona intencionalmente; que un modelo aparezca en el catÃ¡logo no garantiza su admisiÃ³n en producciÃ³n.
- Las entradas aceptadas no garantizan fidelidad creativa.
- Los sitios web se generan como contenido estÃ¡tico por diseÃ±o.
- La creaciÃ³n de PDFs depende de una instalaciÃ³n local de Chrome.
- La disponibilidad y los precios de los modelos pueden cambiar despuÃ©s de sincronizar el catÃ¡logo.
- Ser dueÃ±o de la capa implica mantener una pequeÃ±a pieza de software.

## Confianza en la versiÃ³n

La validaciÃ³n de la versiÃ³n cubre compilaciones de producciÃ³n, contratos de API y base de datos, descubrimiento de MCP, recorridos del navegador, accesibilidad, adaptaciÃ³n a distintos tamaÃ±os de pantalla, estados de error, transiciones entre modelos e instantÃ¡neas visuales.

```bash
npm run test:release
```

## Licencia

Bench Studio Public estÃ¡ disponible bajo la [Licencia MIT](LICENSE).

---

<div align="center">

**Los modelos hacen el trabajo pesado. Bench hace visible la capa que los rodea y la pone en tus manos.**

</div>
