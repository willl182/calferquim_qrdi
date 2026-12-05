# Instrucciones para construir el repositorio `calferquim_qrdi`

Estas instrucciones son para el agente que trabaja desde T3 Code en el PC del director técnico (DT). Tu tarea es construir el repositorio base del sistema QRDI a partir de `PROPUESTA.md` y dejarlo subido a GitHub como repositorio privado.

## 1. Qué vas a construir y para quién

El DT dirige un área de Calidad, Investigación y Desarrollo de cuatro personas en una empresa de fertilizantes. El equipo trabaja con ClickUp, Google Drive y archivos de Excel, Word y PowerPoint. El DT, además, programa y trabaja con agentes; el equipo no.

El repositorio que vas a construir es la capa del DT: su grafo de Logseq, sus borradores, sus scripts y la documentación del sistema. También contiene las piezas que luego se llevan al lado del equipo: las plantillas de oficina y el script del hub.

Lee `PROPUESTA.md` completo antes de escribir nada. Es la fuente de verdad sobre el diseño. Este archivo solo dice qué construir y en qué orden.

## 2. La idea que más fácil se malinterpreta

El sistema debe poder funcionar sin programación; el DT lo opera con programación. Las dos cosas son ciertas a la vez, y es fácil irse a un extremo.

- **Error 1: poner el repositorio como centro del equipo.** Nada de lo que el equipo necesita puede vivir solo en el repo. Lo que redactes para ellos queda marcado como pendiente de publicar en Drive.
- **Error 2: reducir el repo a un accesorio.** Para el DT, Logseq y el repo sí son su centro: ahí vive la ficha completa de cada proyecto, ahí redacta y desde ahí administra.

La sección 2 de la propuesta tiene la tabla de "las dos caras". Úsala como criterio cuando dudes de dónde va algo.

## 3. Reglas de trabajo

- Escribe todo en español.
- Trabaja por etapas, en el orden de la sección 5. Al terminar cada etapa: verifica su criterio, haz un commit con mensaje claro y dale al DT un resumen de dos o tres líneas.
- Pide confirmación antes de: crear el repositorio en GitHub, hacer `push`, instalar paquetes, o cualquier acción fuera de la carpeta del repo.
- No escribas en Drive ni en ClickUp, y no despliegues el hub. Este trabajo termina en el repositorio.
- Si la propuesta no resuelve algo, no inventes: anótalo en `docs/pendientes.md` y sigue. Pregunta al DT solo si te bloquea.
- No copies en el repo información sensible: tokens, contraseñas, formulaciones, datos de personas.

## 4. Restricciones técnicas

**Dos sistemas operativos.** El repo se usará en Windows y Linux.

- `.gitattributes` con finales de línea uniformes (LF).
- En Windows, `git config core.longpaths true`.
- Rutas relativas en todos los scripts y notas. Ninguna ruta absoluta.
- Lo propio de cada PC va en `config.local`, que no se versiona. Se versiona `config.local.ejemplo`.

**Nombres de archivo.** Solo letras sin tilde, números, punto, guion y guion bajo. Sin espacios. Esto incluye las páginas de Logseq: el archivo se nombra con el código (`pages/INV-01.md`) y el título legible va en la propiedad `title::` del primer bloque.

**Nada pesado en git.** `.gitignore` debe excluir PDF, imágenes, video, comprimidos y archivos de Office. Las plantillas de oficina que generes en la etapa 5 van a una carpeta excluida.

**La carpeta del repo no puede estar dentro de Drive, OneDrive ni Dropbox.** Compruébalo al inicio; si lo está, detente y avisa.

**Logseq en modo archivos.** Markdown, un bloque por línea que empieza con `- `, propiedades con `clave:: valor`. No crees `logseq/config.edn`: lo genera Logseq al abrir el grafo.

**ClickUp, plan gratuito.** Sin campos personalizados ni relaciones entre tareas. Todo lo que diseñes debe funcionar con nombre, descripción, estados, etiquetas, responsable, fechas y comentarios.

## 5. Etapas

### Etapa 0. Preparación

1. Lee `PROPUESTA.md`.
2. Verifica `git`, `python` y `gh` (este último es opcional).
3. Verifica que la carpeta no esté en una ubicación sincronizada.
4. Pregunta al DT:
   - dueño del repositorio en GitHub (organización o cuenta personal);
   - nombre y correo para los commits;
   - ruta de Drive en este PC, o si se usa solo por web.

**Terminado cuando:** tienes las tres respuestas y el entorno verificado.

### Etapa 1. Base del repositorio

Crea la estructura y los archivos raíz.

```
calferquim_qrdi/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── .gitattributes
├── .gitignore
├── config.local.ejemplo
├── docs/
├── plantillas/
├── hub/
├── scripts/
├── journals/
├── pages/
├── recursos/
├── gestion/informes/
└── proyectos/
```

Mueve `PROPUESTA.md` e `INSTRUCCIONES_AGENTE.md` a `docs/`.

**`README.md`.** Qué es el repo, qué no es (no es el sistema del equipo), la tabla de las dos caras, la estructura y por dónde empezar.

**`AGENTS.md`.** Reglas permanentes para cualquier agente que trabaje aquí después de ti. Debe cubrir:

1. Contexto del área y del equipo.
2. Principio de las dos caras.
3. Estructura del repo.
4. Convenciones (resumen y enlace a `docs/convenciones.md`).
5. Formato de Logseq.
6. Rutina de sesión: al iniciar, traer cambios y leer `config.local`; al cerrar, actualizar la copia de la tabla de documentos, listar lo pendiente de publicar, correr el verificador, commit y push.
7. Permisos: qué se lee, dónde se escribe en Drive, qué nunca se toca (datos crudos, fotos, fuentes, archivos del equipo).
8. Reglas de ClickUp, incluido el límite de 100 llamadas diarias por MCP.
9. Reglas de análisis: el número lo produce el script, no el modelo; validar el Excel del equipo; entregar script y Excel cuando el análisis es del DT; exclusiones en el código, no borrando filas.
10. Notas de literatura: origen y verificación.
11. Confidencialidad: sección marcada como pendiente de completar por el DT (tarea F0-4), con reglas mínimas mientras tanto.
12. Pedir confirmación antes de publicar, escribir en ClickUp o hacer push.

**`CLAUDE.md`.** Una sola línea: `@AGENTS.md`. No crees `GEMINI.md`: en Antigravity tendría prioridad sobre `AGENTS.md`.

**`scripts/verificar_repo.py`.** Script sin dependencias externas que recorre el repo y falla con código distinto de cero si encuentra: nombres con caracteres no permitidos; nombres que solo difieren en mayúsculas; archivos de extensiones prohibidas; archivos de más de 1 MB. Debe ignorar `.git/` y `logseq/`.

Después: `git init -b main`, configura git, crea `config.local`, corre el verificador y haz el primer commit.

**Terminado cuando:** el verificador pasa, `git status` está limpio y `config.local` no aparece como archivo versionable.

### Etapa 2. Documentación

Divide la propuesta en documentos de consulta dentro de `docs/`. No copies y pegues: cada documento debe poder leerse solo.

| Archivo | Contenido |
|---|---|
| `convenciones.md` | Identificadores, nombres, versiones, estados |
| `estructura_drive.md` | Árbol de Drive, reglas y permisos |
| `clickup.md` | Listas, estados, etiquetas, reglas de uso, límites |
| `procedimientos.md` | Los seis procedimientos manuales, paso a paso |
| `gestion_proyectos.md` | Apertura, seguimiento, semáforo, agendas, riesgos, cierre |
| `datos_y_analisis.md` | Datos crudos, congelado, criterios de aceptación, Excel y validación |
| `reportes.md` | Quién reporta a quién, plantilla, regla 1:3:25 |
| `instalacion.md` | Pasos para dejar listo un PC nuevo (Windows y Linux) |
| `plan_implementacion.md` | Las fases de la propuesta como listas de verificación con ID |
| `pendientes.md` | Dudas y decisiones abiertas que encuentres |

Los procedimientos son la pieza más importante de esta etapa: son la definición de lo que luego hace el hub. Cada uno debe poder seguirlo un analista que no conoce el sistema, en menos de cinco minutos y sin el hub.

**Terminado cuando:** existen los diez documentos, el plan tiene todas las tareas de la propuesta con su ID, y cada procedimiento es una lista numerada de pasos concretos.

### Etapa 3. Plantillas del lado del DT

En `plantillas/`, en Markdown con formato de Logseq cuando sean páginas.

| Archivo | Uso |
|---|---|
| `ficha_proyecto.md` | Ficha completa del proyecto en Logseq |
| `nota_literatura.md` | Nota de un artículo o fuente |
| `protocolo.md` | Borrador de protocolo |
| `informe.md` | Borrador de informe |
| `reporte_avance.md` | Reporte en el formato común |
| `agenda_anotada.md` | Agenda de reunión con decisiones y acciones |
| `entregables_y_roles.md` | Página de entregables con líder y aprobador |
| `registro_riesgos.md` | Riesgos y oportunidades con su respuesta |
| `cierre_proyecto.md` | Lista de cierre y lecciones aprendidas |

Campos mínimos:

- **Ficha de proyecto:** código, título, línea, estado, fecha de apertura, fecha de entrega, responsable, participantes, pregunta o problema, objetivo, alcance, criterios de terminado, insumos de otros proyectos, restricciones, enlaces (carpeta de Drive, tarea de ClickUp, notebook, búsquedas con consulta y fecha), fecha de la última carga de fuentes al notebook, bitácora.
- **Nota de literatura:** referencia completa y DOI, enlace al PDF en Drive, origen (notebook, modelo o propia), verificada (sí o no, y página), hallazgo central, condiciones experimentales reportadas, parámetros y modelos, relevancia para el área, limitaciones, citas textuales con página.
- **Protocolo:** código y versión, entregable al que corresponde, autor y aprobador, fecha de aprobación, registro de cambios, fundamento y notas de literatura en que se apoya, equipos, reactivos, procedimiento numerado, criterios de aceptación, criterios de exclusión de datos, control de desviaciones, seguridad y residuos.
- **Reporte de avance:** las seis secciones de la sección 13 de la propuesta.

**Terminado cuando:** las nueve plantillas existen, usan las convenciones y la ficha se puede copiar a `pages/` sin editar su formato.

### Etapa 4. Proyecto piloto

Crea el esqueleto del primer proyecto.

- `pages/INV-01.md`: ficha de INV-01 Isotermas en suelo a partir de la plantilla. Deja vacío lo que no sepas; no inventes objetivos ni fechas.
- `pages/gerencia.md`: página de gestión del DT, con secciones de compromisos, decisiones y pendientes.
- `proyectos/INV-01_isotermas/`: `README.md`, `documentos.csv` con el encabezado de columnas de la propuesta, y las carpetas `protocolos/`, `datos/`, `analisis/`, `informes/` (con `.gitkeep`).
- `proyectos/INV-01_isotermas/entregables.md`: página de entregables con una propuesta inicial de bloques (protocolo, datos, análisis, informe) y los líderes por definir.

**Terminado cuando:** la estructura existe y no hay ningún dato inventado sobre el proyecto.

### Etapa 5. Plantillas de oficina para el equipo

El equipo trabaja en Excel, Word y PowerPoint, así que necesita las plantillas en esos formatos. Genéralas con un script y déjalas fuera de git.

- Crea `scripts/generar_plantillas.py`. Puede usar `openpyxl`, `python-docx` y `python-pptx`; pide permiso antes de instalarlos y registra las versiones en `scripts/requirements.txt`.
- La salida va a `salida_plantillas/`, que debes agregar a `.gitignore`.
- El DT subirá esa carpeta a `_PLANTILLAS/` en Drive.

Estructura de salida, que reproduce las carpetas modelo:

```
salida_plantillas/
├── proyecto/
│   ├── Ficha_del_proyecto.docx
│   ├── Tabla_de_documentos.xlsx
│   ├── Entregables_y_roles.xlsx
│   ├── Registro_de_riesgos.xlsx
│   └── Ensayos/Registro_de_ensayos.xlsx
├── ensayo/
│   ├── Registro_del_ensayo.xlsx
│   ├── datos_crudos/
│   └── fotos/
├── entregable_protocolo/Protocolo.docx
├── entregable_informe/
│   ├── Informe.docx
│   └── Presentacion.pptx
├── gestion/
│   ├── Reporte_de_avance.docx
│   ├── Agenda_anotada.docx
│   └── Acta_de_cierre.docx
└── recursos/Inventario.xlsx
```

Las columnas de cada hoja están en la sección 9 de la propuesta. En las hojas de cálculo: encabezados en la primera fila, fila congelada, listas desplegables para los campos con valores fijos (estado, tipo, etapa) y una hoja "Instrucciones" con dos o tres líneas de uso. Sin macros.

Las plantillas deben ser sobrias y usables por alguien que no conoce el sistema. No pongas logotipos ni nombres de empresa que no te hayan dado.

**Terminado cuando:** el script corre sin errores en este PC, genera todos los archivos, cada uno abre correctamente y `salida_plantillas/` no aparece en `git status`.

### Etapa 6. Hub

Escribe el script de Google Apps Script, sin desplegarlo.

- `hub/Codigo.gs`: el script.
- `hub/README.md`: cómo desplegarlo en la cuenta del área, qué propiedades configurar y cómo probarlo.

**Comportamiento**, según la sección 8 de la propuesta. Empieza solo con ensayos; deja la estructura lista para agregar proyectos y entregables.

1. Un disparador de tiempo ejecuta la función principal cada 10 minutos.
2. Consulta en la API de ClickUp las tareas de la lista Ensayos que no tienen la etiqueta "estructurado".
3. Para cada una:
   - valida que el nombre empiece con un código de proyecto (`CAL-01`, `INV-01`, `DES-01`);
   - ubica la carpeta del proyecto en Drive y su subcarpeta `Ensayos/`;
   - calcula el siguiente consecutivo a partir de las carpetas existentes;
   - copia la carpeta modelo de ensayo, con sus subcarpetas, y la nombra con el identificador;
   - agrega la fila en el registro de ensayos;
   - renombra la tarea con el identificador;
   - deja un comentario con los enlaces;
   - agrega la etiqueta "estructurado".
4. Si el nombre no cumple, deja un comentario pidiendo corregirlo y no hace nada más.
5. Si algo falla, envía un correo al DT con la tarea y el error.

**Requisitos:**

- El token de ClickUp, los identificadores de listas y carpetas y el correo de aviso se leen de las propiedades del script. Nada de eso va en el código.
- Usa un bloqueo para que dos ejecuciones no se crucen.
- Debe ser seguro ejecutarlo dos veces sobre la misma tarea.
- El resultado debe ser idéntico al del procedimiento manual "Abrir un ensayo" de `docs/procedimientos.md`. Si no coinciden, corrige el que esté mal y deja los dos alineados.

**Verifica contra la documentación oficial.** Antes de escribir las llamadas, consulta la referencia de la API de ClickUp (`developer.clickup.com`) y la de Apps Script. No escribas rutas ni parámetros de memoria. No puedes probar el script desde aquí, así que indícalo en el README como borrador sin probar y lista ahí los pasos de prueba para el DT.

**Terminado cuando:** el script cubre los cinco puntos del comportamiento, no contiene ningún secreto, y el README permite desplegarlo y probarlo sin más ayuda.

### Etapa 7. Subir a GitHub

1. Corre el verificador y revisa `git status`.
2. Con la confirmación del DT, crea el repositorio como privado y haz push.
   - Con `gh`: `gh repo create <dueño>/calferquim_qrdi --private --source=. --remote=origin --push`
   - Sin `gh`: pide al DT crear el repositorio vacío y privado, y agrega el remoto.
3. Comprueba que el repositorio remoto es privado.
4. Marca F1-1 y F1-2 en `docs/plan_implementacion.md`, con la fecha. Commit y push.

**Terminado cuando:** el remoto existe, es privado y contiene todos los commits.

## 6. Lo que no entra en este trabajo

Queda fuera, y no debes intentarlo:

- Crear carpetas o archivos en Drive.
- Crear el espacio, las listas o las tareas en ClickUp.
- Desplegar o ejecutar el hub.
- El script que valida el Excel de análisis. Se escribe cuando exista el primer Excel real del equipo, porque depende de su formato.
- La sincronización automática de la tabla de documentos entre Drive y el repo.
- Configurar Logseq, Zotero o los otros PC.

Si ves una forma rápida de adelantar algo de esta lista, anótala en `docs/pendientes.md` en vez de hacerlo.

## 7. Entrega final

Al terminar, dale al DT un resumen con:

- lo que quedó construido, por etapa;
- lo que no pudiste verificar (como mínimo, el hub);
- el contenido de `docs/pendientes.md`;
- los tres pasos siguientes que le corresponden a él según el plan: abrir el repo en Logseq, subir las plantillas a Drive y desplegar el hub.
