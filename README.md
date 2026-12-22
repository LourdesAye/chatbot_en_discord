# Chatbot de consultas para Discord (RAG con modelo local)

## Resumen

Bot de Discord que responde consultas de estudiantes usando conversaciones previas entre
alumnos y docentes de un curso. Funciona en tres pasos:

1. Lee historiales exportados en JSON y guarda en PostgreSQL las preguntas de los alumnos con
   sus respuestas. Responden los docentes y también los alumnos, incluido el que hizo la
   pregunta. Por ejemplo: *«¿Qué es el patrón Strategy?»* (alumno) → *«El patrón Strategy sirve
   para…»* (docente) → *«Entonces, ¿permite hacer esto…?»* (mismo alumno) → *«Exacto»*
   (docente). Las respuestas de docentes se consideran validadas, y solo las conversaciones
   (pregunta y respuestas) con al menos una respuesta validada se usan después para responder.
2. Convierte la pregunta de cada una de esas conversaciones en un *embedding* (un vector: una
   lista de números) y lo guarda en ChromaDB (una base de datos vectorial). Textos con
   significado parecido quedan cerca entre sí, así se pueden buscar preguntas similares aunque
   no usen las mismas palabras.
3. Ante una consulta nueva, busca las preguntas más parecidas y recupera sus conversaciones.
   Toma oraciones de las respuestas de los docentes y se las pasa a un modelo local (Ollama),
   que redacta la respuesta. Antes de mostrarla, el código revisa cada oración y descarta las
   que no se apoyan en esas oraciones de docentes (ver el paso 5 de
   [Cómo funciona](#cómo-funciona)). Si no encuentra nada parecido, le indica al alumno que
   consulte en el canal de consultas de la materia.
   
Comenzó como una Práctica Profesional Supervisada en la UTN FRBA y lo continué desarrollando
por mi cuenta después de terminarla (ver [Historia del proyecto](#historia-del-proyecto)).
Los términos técnicos están explicados en el [Glosario](#glosario).

## English summary

Discord bot that answers course questions using past student–teacher conversations.
Students often ask the same questions again and again (within days or weeks, over several
months, or in later years), so the bot reuses what teachers have already answered: students
get a quick reply, and teachers don't have to answer the same question over and over.

It stores questions and answers in PostgreSQL, turns each question into an embedding (a list
of numbers, so that texts with similar meaning end up close together) stored in ChromaDB for
semantic search, and generates answers with a local LLM (Ollama). The code then checks the
generated answer and discards any sentence that is not backed by a teacher's fragment.

Started as a supervised professional practice at UTN FRBA (March – July 2025) and continued
independently afterwards. The rest of this document is in Spanish.

## Problema y objetivo

En la asignatura Diseño de Sistemas, a través del canal de consultas de Discord, los alumnos
hacen muchas consultas repetidas. Se repiten a veces al cabo de unos días o semanas, otras
después de uno o varios meses y otras en el año siguiente, y las respuestas de los docentes
quedan dispersas en el historial de Discord. Además, un docente humano puede tardar varias
horas en responder.

La idea es que el conocimiento que ya aportaron los docentes quede almacenado y disponible:

- **Para los alumnos:** pueden preguntarle al bot y recibir una respuesta relativamente
  rápida cuando su consulta ya fue respondida antes.
- **Para los docentes:** se reduce la carga de responder varias veces la misma consulta.
- **Para el curso:** el conocimiento se agrupa en un solo lugar en vez de quedar disperso, y
  los datos del bot (PostgreSQL y ChromaDB) se actualizan con las nuevas preguntas y
  respuestas.

## Cómo funciona

1. **Procesamiento**: el JSON se carga en un DataFrame (una tabla de pandas) y se filtran los
   mensajes sin contenido útil: vacíos, solo emojis, stickers o GIFs, solo signos (como `???`)
   y solo números o símbolos (como `+1`). Después, cada mensaje limpio se convierte en un
   objeto `Mensaje` y se clasifica con reglas, según quién lo escribió (la lista de docentes
   está en la configuración) y según haya o no preguntas abiertas (las que todavía pueden
   recibir respuestas).
   - **Mensaje de un docente:** siempre es una respuesta. Se asocia a todas las preguntas
     abiertas; si no hay ninguna, a las dos últimas cerradas.
   - **Mensaje de un alumno que ya tiene una pregunta abierta:** si llega dentro de los 6
     minutos y esa pregunta aún no tiene respuestas, se une a la pregunta (una consulta enviada
     en varios mensajes). Si es una frase de cierre y ya respondió un docente, la cierra. En
     otro caso es una respuesta, **aunque tenga signo de interrogación**.
   - **Mensaje de un alumno sin una pregunta propia abierta:** si tiene signo de interrogación
     o una frase típica de consulta (como «tengo una duda»), es una pregunta nueva. Si no, es
     una respuesta a las preguntas abiertas o, si no hay ninguna, a las dos últimas cerradas.

   Si no hay preguntas abiertas ni cerradas a las que asociar una respuesta, queda como mensaje
   suelto. En tiempo real, además, una respuesta solo se asocia a una pregunta cerrada si llega
   dentro de los 60 minutos de su última actividad.

   Una pregunta **se cierra** en cualquiera de estos casos (las frases se definen en archivos
   YAML dentro de `config_ejemplo/yaml/`):
   - Su autor escribe un mensaje de hasta 5 palabras con una frase de cierre y ya respondió un
     docente. Frases de ejemplo (`frases_cierre_alumnos.yaml`): «gracias», «muchas gracias»,
     «muchísimas gracias», «perfecto», «buenísimo», «genial», «joya», «ok» y «oka».
   - Un docente usa una frase de cierre en las primeras 5 palabras de su mensaje. Frases de
     ejemplo (`frases_cierre_docente.yaml`): «perfecto», «exacto» y «buenísimo».
   - Ya respondió un docente y pasaron más de 8 horas desde la pregunta, o se juntaron 7
     respuestas. Esto se revisa cuando llega un mensaje nuevo.
2. **Base de datos**: las preguntas cerradas de los alumnos y sus respuestas se guardan en
   PostgreSQL (el esquema se crea con migraciones de Alembic; ver [Glosario](#glosario)). La
   respuesta de un docente se marca como validada; solo las preguntas con al menos una
   respuesta validada pasan a la base vectorial, y se excluyen las **administrativas**
   (contienen frases como «fecha del parcial», definidas en `frases_administrativas.yaml`) y
   las **sin contexto** (de 6 palabras o menos).
3. **Embeddings**: cada una de esas preguntas se convierte en un vector (una lista de números)
   que representa su significado y se guarda en ChromaDB junto con el identificador de la
   pregunta en PostgreSQL, para buscar por similitud de significado y no solo por palabras
   exactas. El modelo de embeddings recomendado es `BAAI/bge-m3`, un modelo multilingüe (el
   que figura en `env.example`), y se puede cambiar con la variable `EMBEDDINGS_MODELO` del
   `.env`. Si no se define, el código usa `paraphrase-multilingual-MiniLM-L12-v2`, más
   liviano. El script `src/comparar_modelos.py` permite comparar modelos con consultas de
   prueba.
4. **RAG** (generar una respuesta apoyándose en información recuperada; ver
   [Glosario](#glosario)): ante una consulta nueva en el canal dedicado al bot, el texto se
   convierte en embedding y se buscan en ChromaDB las preguntas más parecidas (hasta 3). De
   cada conversación recuperada se toman **solo las dos primeras respuestas de docentes**, se
   separan en oraciones, se descartan saludos, preguntas y frases muy cortas, y se eligen las
   más relacionadas con la consulta (hasta 5 fragmentos numerados). Un modelo local de Ollama
   redacta la respuesta a partir de esos fragmentos y debe indicar, al final de cada oración,
   el número del fragmento que la respalda. Las respuestas de alumnos no se le pasan al modelo
   (ver [Limitaciones conocidas](#limitaciones-conocidas)).
5. **Verificación**: el código revisa la respuesta oración por oración y descarta las que no
   tienen una cita válida o cuyas palabras clave no aparecen lo suficiente en el fragmento
   citado (umbral `RAG_MIN_APOYO`). Las palabras que ya estaban en la consulta no cuentan como
   respaldo. Las citas se quitan del texto final: el alumno no las ve.
   Si no queda ninguna oración, el bot no inventa: responde que no encontró información
   suficiente o muestra frases cercanas de docentes con un aviso claro.
6. **Bot de Discord**: ante una consulta, crea un hilo y responde ahí. Además se actualiza en
   tiempo real a partir de canales donde alumnos preguntan y docentes
   responden: cuando una conversación se cierra, se guarda en PostgreSQL y, si corresponde, su
   pregunta se agrega a ChromaDB. Ver [Limitaciones conocidas](#limitaciones-conocidas).

## Requisitos

- Python 3.11
- PostgreSQL
- [Ollama](https://ollama.com) con un modelo descargado (se probó con `qwen2.5:7b`:
  `ollama pull qwen2.5:7b`). Es el valor de `OLLAMA_MODEL` en `env.example`; si no se define,
  el código usa `qwen2.5:3b`. Es opcional: con `RAG_HABILITADO=false` no se usa. Se eligió
  Ollama porque ejecuta el modelo en la computadora propia, de modo que las conversaciones del
  curso no se envían a un servicio de IA externo (ver [Privacidad](#privacidad)), y porque no
  se paga por uso ni tiene cuotas, aunque consume recursos propios (memoria, procesador y
  electricidad). Los modelos `qwen2.5` más grandes responden con más precisión (respuestas más
  correctas y fieles a los fragmentos recibidos), pero usan más memoria RAM y tardan más. De
  menor a mayor consumo de memoria RAM: `1.5b`, `3b` y `7b`.
- Un bot de Discord con el intent privilegiado **Message Content** activado, y permisos para
  enviar mensajes, crear hilos públicos, enviar mensajes en hilos y administrar hilos.

## Instalación

```bash
git clone https://github.com/LourdesAye/chatbot_en_discord.git
cd chatbot_en_discord

python -m venv venv
# Windows (PowerShell): .\venv\Scripts\Activate.ps1
# Linux / macOS:        source venv/bin/activate

pip install -r requirements.txt
```

Copiar `env.example` a `.env` y completar, como mínimo, los datos de PostgreSQL
(`DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`). Para usar el bot de Discord,
completar también `DISCORD_TOKEN` y los canales.

Con la configuración de `env.example`, la primera ejecución descarga el modelo de embeddings
`BAAI/bge-m3`, por lo que necesita conexión a internet. Sus pesos ocupan unos 2,3 GB; se
recomienda tener al menos 5 GB libres para el modelo. Aparte hay que contar las dependencias de
Python y, si se usa Ollama, el modelo de lenguaje (`qwen2.5:7b` ocupa unos 4,7 GB).

## Contexto y datos

Proyecto desarrollado inicialmente en el marco de una Práctica Profesional Supervisada en la
UTN FRBA (materia Diseño de Sistemas), con tutoría de docentes. Se desarrolló y probó con
conversaciones reales de un curso, que se manejan en un entorno local y no forman parte de
este repositorio. **Por privacidad, este repositorio no incluye esos datos**: se reemplazaron
por datos inventados.

- `datos_ejemplo/chat.json`: 45 mensajes ficticios con casos típicos y casos difíciles.
- `config_ejemplo/yaml/`: lista de docentes ficticia y frases de configuración.

## Historia del proyecto

El proyecto tuvo dos etapas.

**Durante la práctica (marzo – julio de 2025, con tutoría docente).**
Una primera versión que ya funcionaba de punta a punta en la parte offline:

- Procesamiento del historial JSON y detección de preguntas y respuestas.
- Base de datos relacional (PostgreSQL) y base vectorial (ChromaDB).
- Búsqueda semántica con embeddings `all-MiniLM-L6-v2` (un modelo liviano).
- Configuración con `.env` y un sistema de logs para tener trazabilidad: permitía revisar el
  funcionamiento del filtrado y la clasificación de mensajes y detectar comportamientos
  anómalos o ajustes pendientes.

En esa etapa prioricé tener código funcional por sobre el diseño y la mantenibilidad: había
código repetido y acoplado, muchos valores hardcodeados, poco manejo de errores y el
repositorio estaba desordenado.

**Después de la práctica (desarrollo individual).**

- Reorganización del repositorio en módulos: `bot`, `configuracion`, `database`,
  `embeddings`, `migraciones_automaticas`, `processing`, `rag` y `utils`.
- Bot de Discord y procesamiento en tiempo real, que reutiliza las reglas del procesamiento
  por lotes (incluido el cierre de conversaciones, que ya existía en el procesamiento offline).
- Generación de respuestas con un modelo local (Ollama) y verificación de cada respuesta
  contra los fragmentos de los docentes.
- Cambio del modelo de embeddings a `BAAI/bge-m3`, un modelo multilingüe, porque el anterior
  estaba pensado para inglés y las consultas son en español; se agregó
  `src/comparar_modelos.py` para comparar modelos. En una prueba chica (13 preguntas y 9
  consultas), `bge-m3` separó las consultas del tema de las ajenas con más margen que
  `all-MiniLM-L6-v2`, a cambio de tardar más por consulta.
- Mejoras de estructura: migraciones de la base con Alembic y reorganización del código con
  algunos patrones de diseño (ver [Glosario](#glosario)).
- Manejo de errores más sistemático: se capturan y registran en los logs los errores de
  conexión y de consulta a PostgreSQL, los errores de comunicación con Ollama y las fallas al
  guardar o indexar una pregunta en tiempo real. Si Ollama no responde, el bot pasa a un modo
  degradado; si falla la selección de fragmentos con embeddings, se usa coincidencia de
  palabras.
- Datos de ejemplo ficticios incluidos en el repositorio (`datos_ejemplo/` y
  `config_ejemplo/`).
- Licencia MIT.

Usé un asistente de IA (Claude) como apoyo durante el desarrollo.

## Ejecución

Desde la raíz del proyecto:

```bash
python src/main_offline.py   # procesa el JSON, crea la base y los vectores
python src/main_bot.py       # inicia el bot de Discord
```

Para probar la generación con Ollama, poner en el `.env` `RAG_HABILITADO=true` y dejar el bot
corriendo.

## Configuración de rutas y logs

Todo se configura desde el `.env` (hay un ejemplo comentado en `env.example`).

### Rutas

`LOG_DIR`, `JSON_DIR`, `CHROMA_DIR` y `CONFIG_DIR` pueden ser:

- **Relativas:** se cuentan desde la raíz del proyecto (por ejemplo `logs`), sin importar desde qué carpeta se ejecute el programa.
- **Absolutas:** se usan tal cual (por ejemplo `D:/datos/chroma`). Sirve para dejar datos privados fuera del repositorio.

La raíz del proyecto se detecta automáticamente. Si una de estas variables no está definida en el `.env`, el código usa por defecto las carpetas `logs`, `json`, `chroma` y `config`. (El archivo `env.example` ya trae `CONFIG_DIR=config_ejemplo` y `JSON_DIR=datos_ejemplo`, que apuntan a los datos ficticios del repositorio.)

`logs/` se crea sola. `json/` y `config/` son datos de entrada y deben existir. `chroma/` la crea ChromaDB al guardar los vectores.

### Logs

El nivel indica qué se escribe como mínimo: `DEBUG` < `INFO` < `WARNING` < `ERROR` < `CRITICAL`.

| Variable | Qué hace |
|---|---|
| `LOG_LEVEL` | Nivel de todos los logs. Si no se define, se usa `INFO`. |
| `LOG_LEVEL_<LOGGER>` | Nivel de un solo logger. Tiene prioridad sobre `LOG_LEVEL`. |

| Logger (`<LOGGER>`) | Archivo en `logs/` | Qué registra |
|---|---|---|
| `CARGA_DB` | `log_persistencia_de_datos.txt` | Guardado de datos en PostgreSQL |
| `CARGA_PROCESADOR` | `log_procesamiento_con_preguntas_cerradas.txt` | Procesamiento de los JSON y preguntas cerradas |
| `PROCESAMIENTO_DE_MENSAJES` | `logs_procesar_mensajes.txt` | Detección de preguntas y respuestas, mensaje por mensaje |
| `PROCESAMIENTO_TIEMPO_REAL` | `log_procesamiento_tiempo_real.txt` | Procesamiento de mensajes nuevos del bot |
| `LOGGER_EMBEDDINGS` | `logs_generacion_embeddings.txt` | Base vectorial |
| `LOGGER_EXTRAER_PREGUNTAS` | `logs_preguntas_para_embeddings.txt` | Preguntas y metadatos usados para los embeddings |
| `RAG_OLLAMA` | `log_rag_ollama.txt` | Generación de respuestas |
| `MIGRACIONES_ALEMBIC` | `log_migraciones_alembic_automaticas.txt` | Migraciones de la base de datos |
| `LOGGER_CARGADOR_YAML` | `cargador_yaml.txt` | Carga de la configuración YAML |
| `CHATBOT_CON_DISCORD` | `log_chatbot_integracion_discord.txt` | Funcionamiento del bot |
| `DISCORD` | `log_discord_*` | Librería discord.py |

Ejemplo:

```
LOG_LEVEL=INFO
LOG_LEVEL_CARGA_DB=DEBUG
```

Todos los archivos quedan en `INFO`, salvo `log_persistencia_de_datos.txt`, que también incluye `DEBUG`.

Aclaraciones:

- El nivel es un **umbral**: con `INFO` se escribe `INFO`, `WARNING`, `ERROR` y `CRITICAL`. No se puede activar solo `INFO`.
- Para investigar un problema, usar `DEBUG`. Para registrar casi nada, usar `CRITICAL`.
- Los nombres van en **mayúsculas y exactos**. Si uno está mal escrito, no se aplica y ese logger usa `LOG_LEVEL`.
- Una variable ya definida en la terminal **tiene prioridad sobre el `.env`**. Si se cambia un valor y no se aplica, revisar la sesión (PowerShell: `Get-ChildItem Env:LOG*`; Git Bash: `env | grep LOG`) y borrar la variable (PowerShell: `Remove-Item Env:LOG_LEVEL`; Git Bash: `unset LOG_LEVEL`), o abrir una terminal nueva.

## Estructura

```
alembic.ini                 configuración de Alembic (migraciones)
config_ejemplo/             configuración de ejemplo (docentes y frases, datos ficticios)
consultas_calibracion.txt   consultas de prueba para calibrar el umbral de similitud
datos_ejemplo/              chat.json de ejemplo (datos ficticios)
docs/pruebas/               informe de pruebas manuales (rutas y logs)
env.example                 ejemplo del archivo .env
LICENSE                     licencia MIT
migrations/                 migraciones de Alembic
README.md
requirements.txt            dependencias de Python
src/
  bot/                              bot de Discord
  configuracion/                    carga de la configuración YAML
  database/                         modelos, carga y acceso a PostgreSQL
  embeddings/                       modelo de embeddings y base vectorial (ChromaDB)
  migraciones_automaticas/          aplica las migraciones de la base al iniciar
  processing/                       detección de preguntas y respuestas (lote y tiempo real)
  rag/                              generación y verificación de respuestas
  utils/                            rutas, logs y utilidades
  comparar_modelos.py               compara modelos de embeddings y sugiere un umbral
  funciones_normalizadoras_de_texto.py   normaliza nombres de usuario y espacios en textos
  main_bot.py                       inicia el bot de Discord
  main_offline.py                   procesa el JSON y crea la base de datos y los vectores
  probar_tiempo_real.py             simula una conversación en tiempo real sin Discord
  validador.py                      reglas de validación (docentes y frases de la configuración)
```

## Privacidad

Este repositorio **no incluye** datos reales: ni historiales de chat, ni usernames de personas,
ni la configuración real del curso. Si se usa con conversaciones de personas reales:

- Obtener la autorización de quienes administran el servidor y avisar a los participantes.
- Guardar la configuración real (la lista de docentes y las frases, en archivos YAML) en una
  carpeta fuera del repositorio y apuntar a ella con `CONFIG_DIR` en el `.env` (por ejemplo,
  `CONFIG_DIR=D:/privado/config_curso`).
- Las carpetas `json/`, `config/`, `logs/` y `chroma/`, y el archivo `.env`, están en
  `.gitignore`. No subirlos.
- El archivo `.env` contiene la contraseña de la base de datos y el token del bot: nunca se
  sube al repositorio. Si se expone por error, hay que regenerar el token del bot desde el
  portal de desarrolladores de Discord y cambiar la contraseña de la base.
- Con `RAG_HABILITADO=false` (el valor de `env.example`), el bot muestra la conversación
  recuperada completa, con nombres de usuario y respuestas de docentes y alumnos.
- Los logs pueden contener texto de mensajes y nombres de usuario. Revisarlos antes de
  compartirlos.

## Pruebas realizadas

Probado manualmente en un servidor de Discord de pruebas, con Ollama (`qwen2.5:7b`) y con
el conjunto de datos ficticio de `datos_ejemplo/`:

- Consulta cubierta por conversaciones anteriores: responde con lo que dijo un docente.
- Consulta sin información relacionada: responde que no encontró nada, sin inventar.
- Ollama apagado: pasa a un modo degradado y muestra frases de docentes con un aviso claro.
- Actualización en tiempo real: una pregunta, la respuesta de un docente y el cierre del
  alumno se guardan en la base de datos, la pregunta se agrega a ChromaDB y el bot las usa
  en consultas posteriores.

Además hay un informe de pruebas manuales de rutas y logs:
[`docs/pruebas/informe-pruebas-manuales-rutas-y-logs.md`](docs/pruebas/informe-pruebas-manuales-rutas-y-logs.md).

## Limitaciones conocidas

- La calidad de las respuestas no se midió con métricas: las pruebas fueron manuales.
- La verificación de las respuestas se basa en coincidencia de palabras, no en el significado:
  puede descartar una oración correcta redactada con otras palabras, y no detecta una oración
  que reordene o reformule frases usando las mismas palabras.
- La clasificación de mensajes usa reglas y puede cometer errores:
  - Un mensaje de un docente se asocia a todas las preguntas abiertas (o a las dos últimas
    cerradas), por lo que puede quedar en una pregunta equivocada.
  - Si un alumno tiene una pregunta abierta y hace otra distinta, la nueva se guarda como
    respuesta de la anterior (salvo que se una a ella por llegar enseguida).
  - Las frases de cierre se buscan como texto contenido en el mensaje, así que una palabra que
    las incluya (por ejemplo, «ok» dentro de «token») puede cerrar una pregunta por error.
- El modelo solo recibe oraciones de respuestas de docentes. Si un alumno plantea la
  explicación en su mensaje y el docente contesta solo «exacto», esa conversación no aporta
  ningún fragmento, porque lo valioso quedó en el texto del alumno.
- Los logs guardan en nivel DEBUG el texto de los mensajes y el autor.
- Con `RAG_HABILITADO=false`, la respuesta muestra los nombres de usuario de quienes
  respondieron originalmente.
- Las preguntas abiertas en tiempo real (las que todavía no se cerraron) viven solo en la
  memoria del programa: si `main_bot.py` se detiene (por ejemplo, se cierra la terminal donde
  se ejecuta, se reinicia o se apaga la computadora), se pierden. Además, una pregunta que pasa
  24 horas sin respuesta de un docente se descarta.

## Próximos pasos

**Código**

- Tests automáticos.
- Mover a la configuración los valores fijados en el código: cierre a las 8 horas o 7
  respuestas, unión de mensajes dentro de 6 minutos, descarte a las 24 horas, ventana de 60
  minutos para respuestas tardías, límite de 6 palabras para «sin contexto», y cantidad de
  preguntas recuperadas (3), de fragmentos (5) y de respuestas de docentes por conversación (2).
- Mejorar la asociación de mensajes cuando hay varias preguntas abiertas y la detección de si un
  mensaje es una respuesta o una pregunta nueva según el contexto (por ejemplo, combinando las
  reglas con un modelo de lenguaje).
- Aprovechar las explicaciones de alumnos que un docente confirma (por ejemplo, con «exacto»).
- Evaluar una verificación basada en embeddings (por significado), además de la de palabras.

**Datos y análisis**

- Hacer un Análisis Exploratorio de Datos (EDA) del historial.
- Armar un conjunto fijo de preguntas de prueba para medir la calidad de las respuestas de
  forma repetible.

**Documentación**

- Requerimientos funcionales.
- Diagrama de entidad-relación y diagrama de clases.
- Documento de decisiones de diseño.

## Glosario

- **Conversación**: una pregunta de un alumno junto con sus respuestas (de docentes, del mismo alumno y de otros
  alumnos).
- **Pregunta abierta / cerrada**: una pregunta está abierta mientras puede recibir respuestas y
  se cierra cuando la conversación termina (ver [Cómo funciona](#cómo-funciona)).
- **Respuesta validada**: respuesta escrita por un docente.
- **Base de datos relacional (PostgreSQL)**: guarda los datos en tablas (preguntas, respuestas,
  autores, mensajes).
- **Base vectorial (ChromaDB)**: guarda embeddings y permite buscar los más parecidos a uno dado.
- **Embedding**: vector (lista de números) que representa el significado de un texto; textos
  con significado parecido quedan cerca entre sí.
- **Búsqueda semántica**: búsqueda por similitud de significado, no solo por palabras exactas.
- **LLM (Large Language Model, modelo de lenguaje de gran tamaño)**: programa de inteligencia
  artificial (IA) entrenado con grandes cantidades de texto que genera texto, como `qwen2.5`.
- **Ollama**: programa que permite ejecutar un LLM en la computadora propia.
- **RAG (Retrieval-Augmented Generation, generación aumentada por recuperación)**: primero se
  recupera (*retrieval*) información relevante, esa información se agrega (*augmented*) a la
  consulta que recibe el modelo y el modelo genera (*generation*) la respuesta a partir de ella.
- **Fragmento**: oración de una respuesta de docente, numerada, que se le pasa al modelo como
  contexto.
- **Verificación de la respuesta**: control del código que descarta las oraciones de la
  respuesta del modelo que no citan un fragmento o no se apoyan en él.
- **Umbral**: valor mínimo que se debe alcanzar para aceptar algo; por ejemplo, la proporción
  mínima de palabras de una oración que debe aparecer en el fragmento citado (`RAG_MIN_APOYO`).
- **Migración (Alembic)**: cambio versionado en la estructura de la base de datos; Alembic es la
  herramienta que las crea y las aplica.
- **Patrón de diseño**: forma conocida de organizar el código para resolver un problema
  recurrente.
- **DataFrame**: tabla de datos en memoria de la librería pandas.
- **Hilo (Discord)**: conversación separada dentro de un canal.
- **Intent Message Content**: permiso de Discord que permite al bot leer el texto de los mensajes.
- **Variable de entorno / `.env`**: configuración que se guarda en un archivo fuera del código
  (por ejemplo, contraseñas y rutas).
- **Log**: archivo donde el programa registra lo que hace, para revisarlo después.
- **Modo degradado**: funcionamiento reducido cuando falla un componente; aquí, mostrar frases de
  docentes cuando Ollama no responde.
- **Hardcodeado**: valor escrito directamente en el código en lugar de estar en la configuración.
- **EDA (Análisis Exploratorio de Datos)**: revisión inicial de los datos para conocerlos y
  resumirlos antes de modelarlos.

## Licencia

Distribuido bajo licencia MIT. Ver el archivo [LICENSE](LICENSE).
