ï»¿<div align="center">

# Bench Studio

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

### Deja de alquilar la interfaz. Haz tuya la capa creativa.

Un estudio creativo local primero para imêÂ¡genes, videos, sitios web, PDFs con diseêÂ±o y flujos de trabajo con agentes de IA.

[![MIT License](https://img.shields.io/badge/license-MIT-6D7CFF.svg)](LICENSE)
![Node 22.5+](https://img.shields.io/badge/node-22.5%2B-171A21.svg)
![37 model routes](https://img.shields.io/badge/model_routes-37-6D7CFF.svg)
![MCP ready](https://img.shields.io/badge/MCP-ready-171A21.svg)

**[Inicio rêÂ¡pido](#run-it-in-three-minutes)** êÂ· **[CêÂ³mo funciona](#the-system-in-30-seconds)** êÂ· **[Conectar un agente](#use-it-from-claude-codex-or-cursor)** êÂ· **[Seguridad](SECURITY.md)**

</div>

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-bench-studio-public/

![Bench Studio model catalog](docs/bench-studio-models.png)

Bench Studio reêÂºne **37 rutas seleccionadas para imêÂ¡genes y videos**, refinamiento de prompts,
controles adaptados a las capacidades, custodia local de archivos y un registro transparente de costos
en una sola interfaz. Claude, Codex, Cursor
y otros clientes compatibles tambiêÂ©n pueden acceder al mismo sistema a travêÂ©s de MCP.

Tus claves permanecen en el servidor de tu mêÂ¡quina. Puedes editar tus prompts antes de
gastar. Tus resultados se duplican localmente. Tus costos se registran en unidades reales
en lugar de desaparecer en crêÂ©ditos misteriosos.

> [!NOTE]
> Esta es la distribuciêÂ³n pêÂºblica depurada. No incluye historial de generaciêÂ³n,
> cargas, base de datos privada, rutas personales, credenciales ni artefactos
> de compilaciêÂ³n locales. Tu archivo comienza vacêÂ­o.

## Por quêÂ© existe

La mayorêÂ­a de los productos de IA creativa combinan cinco componentes êÂºtiles ê¢â¬âacceso a modelos, mejora de prompts, enrutamiento, almacenamiento y facturaciêÂ³nê¢â¬â y luego ocultan las conexiones detrêÂ¡s de un plan mensual.
Bench mantiene la comodidad y permite inspeccionar cada conexiêÂ³n.

| En lugar deê¢â¬Â¦ | Bench te ofreceê¢â¬Â¦ |
| --- | --- |
| La hoja de ruta de modelos de un proveedor | Un registro seleccionado que puedes ampliar o reemplazar |
| Una caja de carga genêÂ©rica | Controles derivados de las entradas que acepta cada endpoint |
| Una reescritura invisible del prompt | Un borrador editable y especêÂ­fico para el modelo antes del envêÂ­o |
| CrêÂ©ditos abstractos | Una estimaciêÂ³n previa y metadatos del gasto registrado |
| Resultados atrapados en la galerêÂ­a de una cuenta | Archivos duplicados localmente y metadatos duraderos |
| Un flujo de trabajo limitado a la interfaz | Las mismas capacidades a travêÂ©s de la interfaz y MCP |
| Esperar la siguiente funciêÂ³n | CêÂ³digo fuente que puedes inspeccionar, cambiar y ampliar |

Bench **no** es dueêÂ±o de los modelos subyacentes. Te da el control de la capa portêÂ¡til que conecta tus ideas, herramientas, proveedores, archivos y costos.

## EjecêÂºtalo en tres minutos

### Lo que necesitas

- Node.js **22.5+**; se recomienda Node 24 porque Bench usa `node:sqlite`.
- npm.
- Una clave de API de [fal.ai](https://fal.ai/) para generar imêÂ¡genes y videos.
- Google Chrome para imprimir PDFs y hacer una revisiêÂ³n visual previa.
- Opcional: una clave de API de Google para refinar prompts.
- Opcional: una instalaciêÂ³n de Codex con sesiêÂ³n iniciada para crear sitios web y documentos.

### 1. Clona e instala

```bash
git clone https://github.com/promptadvisers/bench-studio-public.git
cd bench-studio-public
npm install
```

### 2. AêÂ±ade credenciales del lado del servidor

Bench lee las credenciales desde `~/.env`. Nunca pongas claves de proveedores en variables de Vite ni las confirmes en el repositorio.

```dotenv
FAL_KEY=<your-fal-key>
GOOGLE_API_KEY=<your-optional-google-key>
```

`FAL_KEY` es obligatorio para generar contenido multimedia. Sin `GOOGLE_API_KEY`, Bench
sigue funcionando y envêÂ­a tu prompt original sin refinarlo.

### 3. Inicia el estudio

```bash
npm run dev
```

Abre **[http://localhost:5200](http://localhost:5200)**.

| Servicio | DirecciêÂ³n |
| --- | --- |
| Studio | `http://localhost:5200` |
| API local | `http://localhost:8787` |
| Resumen de estado y capacidades | `http://localhost:8787/api/health` |

Si alguno de los puertos estêÂ¡ ocupado:

```bash
PORT=8790 BENCH_API_PORT=8790 BENCH_WEB_PORT=5201 npm run dev
```

## QuêÂ© puedes crear

| Espacio de trabajo | QuêÂ© ofrece |
| --- | --- |
| **Create** | ImêÂ¡genes y videos con referencias adaptadas al modelo, controles, borradores de prompts editables, cotizaciones, progreso y resultados integrados. |
| **Model catalog** | Rutas seleccionadas de texto a imagen, ediciêÂ³n de imêÂ¡genes, texto a video, imagen a video y video de referencia. |
| **Results** | Un archivo local con el prompt enviado, el modelo, la URL del proveedor, el archivo local y el costo registrado. |
| **Websites** | Sitios estêÂ¡ticos originales con cêÂ³digo fuente editable, una vista previa local y un paquete descargable. |
| **Documents** | PDFs con diseêÂ±o, basados en HTML editable, impresiêÂ³n con Chromium y revisiêÂ³n previa de desbordamiento. |
| **Connect** | ConfiguraciêÂ³n de MCP adaptada a la mêÂ¡quina y una skill portêÂ¡til para agentes compatibles. |

![Bench Studio create workspace](docs/bench-studio-create.png)

## El sistema en 30 segundos

```mermaid
flowchart LR
    Idea["Tu idea"] --> Client{"êÂ¿CêÂ³mo quieres trabajar?"}
    Client -->|Crear manualmente| UI["Estudio React"]
    Client -->|Delegar a un agente| MCP["Servidor MCP"]

    UI --> API["API solo para loopback"]
    MCP --> API

    API --> Prompt["Refinamiento de prompts editable"]
    API --> Router["Enrutador adaptado a las capacidades"]
    API --> Quote["Motor de cotizaciêÂ³n y precios"]

    Prompt --> Router
    Router --> Fal["API de modelos de fal.ai"]
    Fal --> Mirror["Copia local de archivos multimedia"]

    API --> Projects["Ejecutor de sitios web y PDFs"]
    Projects --> Archive["CêÂ³digo fuente de proyectos inspeccionable"]

    Quote --> Ledger[("Registro local SQLite")]
    Mirror --> Ledger
    Archive --> Ledger
```

El navegador nunca recibe secretos de proveedores. Se comunica con un servicio local que
valida las cargas especêÂ­ficas de cada modelo, administra las credenciales, transmite el progreso, duplica
los artefactos y registra metadatos duraderos.

## Elige la estrategia de conexiêÂ³n adecuada

Bench usa un agregador porque un êÂºnico modelo de autenticaciêÂ³n y cola es la forma
prêÂ¡ctica de admitir un catêÂ¡logo amplio e intercambiable. No es la
êÂºnica arquitectura vêÂ¡lida.

```mermaid
flowchart TB
    Need{"êÂ¿QuêÂ© necesitas realmente?"}
    Need -->|Un modelo estable| Direct["Usa su API oficial"]
    Need -->|Muchos modelos intercambiables| Bench["Usa Bench + un agregador"]

    Direct --> D1["Posiblemente, el menor precio por ruta"]
    Direct --> D2["Una integraciêÂ³n por proveedor"]
    Direct --> D3["Ideal para un flujo de trabajo especêÂ­fico"]

    Bench --> B1["Un solo modelo de autenticaciêÂ³n y cola"]
    Bench --> B2["Controles y registros coherentes"]
    Bench --> B3["Ideal para un estudio flexible"]
```

Un agregador no siempre es la opciêÂ³n mêÂ¡s barata. Bench hace explêÂ­cito ese costo de conveniencia en vez de llamarlo êÂ«recargo ceroêÂ».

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
    R-->>B: Controles, lêÂ­mites y unidad de precio
    B-->>U: Prompt editable y estimaciêÂ³n previa
    U->>B: Aprueba la generaciêÂ³n
    B->>F: Carga validada y especêÂ­fica del modelo
    F-->>B: Progreso de la cola y URL del resultado
    B->>L: Duplica los archivos multimedia y guarda los metadatos
    B-->>U: Resultado local, resultado del proveedor y costo registrado
```

Bench registra lo que se enviêÂ³. Nunca afirma que una referencia adjunta influyêÂ³ en un resultado solo porque una API aceptêÂ³ el campo; la fidelidad creativa aêÂºn requiere revisiêÂ³n humana.

## Inteligencia sobre los modelos, no un menêÂº desplegable lleno de URLs

Cada endpoint tiene supuestos distintos. Algunos aceptan una imagen, otros aceptan
una lista, algunos requieren un fotograma inicial y otros no aceptan referencias. Bench mantiene el descubrimiento separado de la admisiêÂ³n para producciêÂ³n:

```mermaid
flowchart LR
    Catalog["CatêÂ¡logo en vivo del proveedor"] --> Discover["InstantêÂ¡nea de descubrimiento"]
    Discover --> Evidence["Evidencia de esquemas y precios"]
    Evidence --> Review{"êÂ¿Es seguro para producciêÂ³n?"}
    Review -->|TodavêÂ­a no| Observe["Mantenerlo observable"]
    Review -->|SêÂ­| Registry["Registro seleccionado"]
    Registry --> UI["Controles de interfaz pertinentes"]
    Registry --> MCP["Entradas MCP validadas"]
```

Esto evita que un modelo reciêÂ©n publicado, renombrado o con especificaciones incompletas interrumpa silenciosamente un flujo de trabajo de pago.

## El refinamiento de prompts permanece visible

1. Escribe una solicitud creativa normal.
2. Bench aêÂ±ade la estructura que probablemente entenderêÂ¡ el modelo seleccionado.
3. Revisa el prompt reescrito como borrador editable.
4. CêÂ¡mbialo o rechêÂ¡zalo antes de gastar nada.
5. Guarda el prompt final enviado junto con el resultado.

Si no hay una clave de Google configurada, el prompt original se envêÂ­a sin cambios
y la interfaz informa que el refinamiento estêÂ¡ desactivado.

## Transparencia de costos sin cêÂ¡lculos publicitarios

Antes del envêÂ­o, Bench estima el costo a partir de la unidad de precio del modelo y los
parêÂ¡metros solicitados. Al finalizar, registra el monto facturado cuando el proveedor expone suficientes datos del comprobante.

```mermaid
flowchart LR
    Params["Modelo + duraciêÂ³n + resoluciêÂ³n + cantidad"] --> Estimate["EstimaciêÂ³n previa"]
    Estimate --> Approval["AprobaciêÂ³n explêÂ­cita"]
    Approval --> Run["EjecuciêÂ³n del proveedor"]
    Run --> Record["Costo registrado + nivel de confianza"]
```

Los precios cambian. Las estimaciones no son garantêÂ­as. Bench distingue entre valores estimados,
medidos y registrados, en vez de presentar los tres como si fueran el mismo dato.

## Los lêÂ­mites de tus datos locales

El repositorio comienza sin directorio `data/`. Bench lo crea en la primera ejecuciêÂ³n:

```text
data/
ê¢âÅê¢ââ¬ê¢ââ¬ bench.db              # generaciones, recursos, gastos y proyectos
ê¢âÅê¢ââ¬ê¢ââ¬ inputs/               # cargas duplicadas localmente
ê¢âÅê¢ââ¬ê¢ââ¬ outputs/              # generaciones duplicadas localmente
ê¢âÅê¢ââ¬ê¢ââ¬ previews/             # carteles locales de video
ê¢ââê¢ââ¬ê¢ââ¬ projects/             # archivos fuente de sitios web y documentos
```

Git ignora todo el directorio. Al eliminar un resultado, se borran su registro en la base de datos local y sus archivos duplicados. Esto no significa que se eliminen las copias que conserve un proveedor externo de modelos.

```mermaid
flowchart LR
    Browser["Interfaz del navegador\nsin claves de proveedores"] --> Local["API loopback\nclaves + validaciêÂ³n"]
    Agent["Cliente MCP local"] --> Local
    Local --> Provider["Proveedor externo de modelos"]
    Local --> Disk["SQLite local + archivos"]
```

## êÅ¡salo desde Claude, Codex o Cursor

Inicia Bench, abre **Connect**, elige tu cliente y copia la configuraciêÂ³n generada. Bench inserta la ruta absoluta correcta para la mêÂ¡quina actual;
el repositorio no incluye el directorio personal de ningêÂºn usuario.

El servidor MCP ofrece once herramientas especêÂ­ficas para:

- descubrir modelos e inspeccionar contratos de capacidades;
- cargar archivos multimedia locales de referencia;
- generar imêÂ¡genes y videos;
- consultar resultados, vistas previas y gastos;
- crear y consultar proyectos de sitios web o documentos;
- recuperar artefactos de proyectos locales.

La skill incluida en `integrations/skills/bench-studio/` ofrece criterios y orientaciêÂ³n para los flujos de trabajo. MCP proporciona la capa de ejecuciêÂ³n en vivo.

## Mapa del proyecto

```text
arckhe-bench-studio-public/
ê¢âÅê¢ââ¬ê¢ââ¬ src/                     # Interfaz React
ê¢âÅê¢ââ¬ê¢ââ¬ server/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ server.mjs           # API loopback y orquestaciêÂ³n
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ mcp.mjs              # Servidor MCP por stdio
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ registry.json        # Lista de modelos seleccionados para producciêÂ³n
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ capabilities.json    # Contratos de entradas aceptadas
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ profiles/            # Inteligencia sobre prompts y precios
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ mcp-app/             # Interfaz MCP integrada
ê¢âÅê¢ââ¬ê¢ââ¬ integrations/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ skills/bench-studio/ # Skill portêÂ¡til de flujo de trabajo para agentes
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ macos/               # Plantillas opcionales de launch-agent
ê¢âÅê¢ââ¬ê¢ââ¬ tests/                   # Contratos, persistencia, API, accesibilidad y E2E
ê¢âÅê¢ââ¬ê¢ââ¬ docs/                    # Recursos multimedia del README pêÂºblico
ê¢âÅê¢ââ¬ê¢ââ¬ .env.example             # Solo valores de marcador
ê¢ââê¢ââ¬ê¢ââ¬ package.json
```

## Comandos êÂºtiles

| Comando | PropêÂ³sito |
| --- | --- |
| `npm run dev` | Iniciar la API local y la interfaz web. |
| `npm run build` | Compilar la aplicaciêÂ³n web para producciêÂ³n. |
| `npm run registry` | Reconstruir el registro seleccionado de modelos. |
| `npm run capabilities` | Reconstruir el manifiesto de capacidades. |
| `npm run catalog:sync` | Actualizar la informaciêÂ³n del catêÂ¡logo del proveedor y la evidencia de precios. |
| `npm run mcp` | Iniciar el servidor MCP por stdio. |
| `npm run test:contracts` | Ejecutar pruebas de API, persistencia y contratos de modelos. |
| `npm run test:mcp` | Probar el descubrimiento de MCP y el comportamiento multimedia. |
| `npm run test:e2e` | Ejecutar recorridos del navegador y verificaciones de accesibilidad. |
| `npm run test:release` | Ejecutar toda la validaciêÂ³n de la versiêÂ³n. |

## Seguridad y privacidad

- La API se enlaza a loopback de forma predeterminada. No la expongas pêÂºblicamente sin autenticaciêÂ³n y un modelo de amenazas deliberado.
- Las claves se leen del lado del servidor desde `~/.env` y nunca se devuelven a la interfaz.
- `.env*` estêÂ¡ ignorado, excepto `.env.example`, que solo contiene valores de marcador.
- Se ignoran los datos locales, informes, compilaciones generadas, resultados de pruebas y traspasos.
- Un proveedor externo puede conservar los archivos multimedia generados segêÂºn sus têÂ©rminos.
- La creaciêÂ³n de sitios web y documentos puede invocar un agente de programaciêÂ³n autenticado localmente. Revisa el cêÂ³digo fuente generado antes de publicarlo.

Lee [SECURITY.md](SECURITY.md) antes de exponer, modificar o redistribuir el servicio.

## LêÂ­mites claros

- Bench es una herramienta local para un solo usuario, no un producto SaaS alojado para varios clientes.
- El registro se selecciona intencionalmente; que un modelo aparezca en el catêÂ¡logo no garantiza su admisiêÂ³n en producciêÂ³n.
- Las entradas aceptadas no garantizan fidelidad creativa.
- Los sitios web se generan como contenido estêÂ¡tico por diseêÂ±o.
- La creaciêÂ³n de PDFs depende de una instalaciêÂ³n local de Chrome.
- La disponibilidad y los precios de los modelos pueden cambiar despuêÂ©s de sincronizar el catêÂ¡logo.
- Ser dueêÂ±o de la capa implica mantener una pequeêÂ±a pieza de software.

## Confianza en la versiêÂ³n

La validaciêÂ³n de la versiêÂ³n cubre compilaciones de producciêÂ³n, contratos de API y base de datos, descubrimiento de MCP, recorridos del navegador, accesibilidad, adaptaciêÂ³n a distintos tamaêÂ±os de pantalla, estados de error, transiciones entre modelos e instantêÂ¡neas visuales.

```bash
npm run test:release
```

## Licencia

Bench Studio Public estêÂ¡ disponible bajo la [Licencia MIT](LICENSE).

---

<div align="center">

**Los modelos hacen el trabajo pesado. Bench hace visible la capa que los rodea y la pone en tus manos.**

</div>
