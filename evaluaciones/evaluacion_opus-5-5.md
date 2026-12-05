# Evaluación de la propuesta QRDI (versión 2, 2026-12-04)

Evaluador: Claude Opus 5.5. Fecha: 2026-12-04. Documentos evaluados: `PROPUESTA.md` e `INSTRUCCIONES_AGENTE.md`. Evaluación independiente; no se leyeron otras evaluaciones.

## Veredicto

La propuesta es sólida en lo conceptual: el principio rector (sección 2), la regla de "procedimiento primero, automatización después" (sección 9), la renuncia explícita a campos personalizados de ClickUp y la gestión ligera de proyectos (sección 10) son decisiones acertadas para un equipo de cuatro. Pero no está lista para ejecutarse tal como está. Tiene un vacío técnico que bloquea el hub (¿los registros son Excel o Google Sheets?), un diseño del hub que choca con su propio procedimiento manual y producirá duplicados, un problema de gobierno que no se menciona (datos de la empresa en cuentas de consumo, ClickUp gratuito, GitHub personal, PC personales y modelos de IA, sin aprobación de TI ni de gerencia), y un plan de diez semanas que pone todo el peso en una sola persona y que no es realista. Además, el propio diseño no cumple del todo la primera prueba del principio rector: la ficha completa y los borradores viven solo en la capa del DT. Recomiendo corregir seis puntos antes de empezar (ver la sección final); el resto puede esperar al final del piloto.

## Fortalezas

- **Principio rector con dos pruebas comprobables** (sección 2). Pocas propuestas de este tipo ponen un criterio tan claro para decidir. La tabla de "las dos caras" sirve de verdad para resolver dónde va cada cosa.
- **Procedimientos antes que el hub** (sección 9). El hub no tiene que definir el sistema; solo ejecuta lo que ya está escrito. Esto reduce mucho el riesgo de depender de él.
- **Uso honesto del plan gratuito de ClickUp** (sección 7). No adjuntar archivos, no usar campos personalizados ni relaciones, y dejar el contenido en Drive y solo el estado en ClickUp es la forma correcta de sobrevivir a ese plan. La mayoría de los límites citados son correctos (ver "Supuestos").
- **Disciplina de datos independiente de programar** (sección 12): original intocable, congelado, criterios escritos antes del ensayo, exclusiones anotadas sin borrar filas, trazabilidad hasta la versión del protocolo. Es buena práctica de laboratorio, con o sin el sistema.
- **Regla de agentes y números** (sección 14): "ningún resultado numérico sale de una conversación con un modelo". Es la regla más importante de la capa del DT y está bien formulada.
- **Semáforo como petición de ayuda** (sección 10) y una tarea por entregable o ensayo, sin microtareas (sección 7). Esto reduce el riesgo de microgestión.
- **`INSTRUCCIONES_AGENTE.md` está bien acotado**: dice qué no hacer (sección 6), cuándo pedir confirmación (sección 3), prohíbe inventar datos del piloto (etapa 4) y exige verificar la API contra la documentación oficial (etapa 6). Nombrar los dos errores de interpretación (sección 2 de las instrucciones) es muy útil para un agente.

## Problemas, ordenados por gravedad

### Graves: bloquean o comprometen el diseño

**G1. No está definido si los registros son Excel o Google Sheets, y el hub depende de eso.** Secciones 2, 4, 6, 8 y 9; etapas 5 y 6 de las instrucciones.
La sección 2 y la sección 4 dicen que el equipo trabaja en Excel, y la etapa 5 genera `Registro_de_ensayos.xlsx`, `Tabla_de_documentos.xlsx` e `Inventario.xlsx` para subirlos a Drive. Pero el hub (sección 8, paso 5; etapa 6, punto 3) tiene que "agregar la fila en el registro de ensayos" desde Apps Script, y `SpreadsheetApp` solo abre hojas nativas de Google, no `.xlsx` alojados en Drive. Si el archivo se convierte a Google Sheets, el equipo ya no trabaja "en Excel" y el CSV de la sección 2 se exporta de otra forma. Si no se convierte, el hub no puede escribir. Lo mismo pasa con F3-4 (llenar la tabla de documentos) y con la afirmación de que la hoja de Drive "es la que manda". Ninguno de los dos documentos lo resuelve, y es la primera decisión de implementación del hub.

**G2. El hub y el procedimiento manual no conviven: producen ensayos duplicados.** Sección 8, sección 9 ("Abrir un ensayo a mano"), sección 2 prueba 2; etapa 6.
- El procedimiento manual no incluye poner la etiqueta "estructurado". Si un analista abre un ensayo a mano (prueba 2, criterio 7, F2-6) con el hub encendido, la tarea queda sin etiqueta y con un nombre que empieza por el código del proyecto. En la siguiente revisión el hub la procesa otra vez y crea `E05` para un ensayo que ya es `E04`.
- La fuente del consecutivo no es la misma en los dos casos. La sección 9 (paso 2) y la sección 8 implican el registro de ensayos; la etapa 6 dice "a partir de las carpetas existentes". Si el registro y las carpetas no coinciden, el hub y la persona asignan números distintos.
- La secuencia de la etapa 6 (copiar carpeta, fila, renombrar, comentar, etiquetar) no es transaccional. Si falla después de copiar la carpeta y antes de etiquetar, la siguiente ejecución crea otro consecutivo. Pedir que "sea seguro ejecutarlo dos veces" sin decir cómo (por ejemplo, guardando el ID de la tarea de ClickUp en el registro y buscándolo antes de crear) deja abierta exactamente la falla más probable.
- Con un error persistente, "envía un correo al DT" cada 10 minutos son 144 correos al día. En una cuenta de consumo, el límite es de 100 destinatarios diarios (verificado), así que el aviso se agota y deja de funcionar justo cuando más se necesita.

**G3. Gobierno y confidencialidad: el sistema saca información de la empresa a servicios personales o gratuitos sin pedir autorización.** Secciones 4, 6, 14, 15, 16 y 17 (fase 0).
- La "cuenta de Google del área" (sección 6, F0-2) es, por lo que se describe, una cuenta de consumo, no de Google Workspace. Ni la propuesta ni el plan contemplan la aprobación de TI, del área legal o de gerencia para guardar formulaciones, resultados de ensayos y documentos de la empresa en esa cuenta, en ClickUp gratuito (donde los invitados tienen permisos completos de edición que no se pueden cambiar, verificado), en GitHub, en dos PC personales con Linux (sección 15), en NotebookLM o en modelos de terceros.
- La empresa ya tiene OneDrive o SharePoint (sección 4), pero se usan solo como respaldo. La propuesta no explica por qué no se usa la plataforma corporativa como base. Es la primera pregunta que hará gerencia o TI, y puede tumbar el proyecto a mitad del piloto.
- F0-4 (reglas de confidencialidad) queda como pendiente y las instrucciones solo piden un marcador de posición en `AGENTS.md` (punto 11). Eso significa que los agentes empiezan a trabajar antes de que exista la política.
- El repositorio ya tiene un remoto en una cuenta personal de GitHub (ver I1), aunque F0-1 dice que el dueño está por decidir.

**G4. El riesgo de que los archivos queden a nombre de cuentas personales no está mitigado como se dice.** Sección 18, fila 3; sección 16.
En una "Mi unidad" de consumo, que la cuenta del área sea dueña de la carpeta raíz no la hace dueña de los archivos que suben los demás. Cada archivo o foto subido por un analista, incluso desde el celular (sección 6), es propiedad de quien lo sube. Si esa persona se va y se elimina su cuenta, sus archivos se pierden. Esto solo se resuelve con unidades compartidas (requieren Workspace), con transferencias periódicas de propiedad o con el hub copiando los archivos. Además, los 15 GB gratuitos de una cuenta de consumo se comparten con Gmail y van a limitar las fotos, los PDF y los datos crudos acumulados. La sección 20, criterio 8 ("costo cero"), oculta este límite. (Comportamiento conocido; no lo verifiqué en esta sesión.)

**G5. El diseño no pasa del todo su propia prueba 1 (sección 2), y los criterios de éxito no la miden.** Secciones 2, 11, 13, 14 y 20.
La prueba 1 dice que si el PC del DT desaparece o llega un director que no programa, el equipo sigue igual. Pero:
- La "ficha completa" vive solo en Logseq (sección 2, tabla; sección 11, etapa 1); el equipo solo ve espejos. Lo que no está en el espejo (insumos, restricciones, enlaces a búsquedas, bitácora del DT) se pierde para un director nuevo.
- Las etapas 2 a 5 del flujo (literatura, fuentes, notas, borrador del protocolo) son del DT y viven en el repo o en Zotero. Un director que no programa hereda un repositorio Git y un grafo de Logseq.
- El dueño del repo (F0-1) puede ser una cuenta personal; de hecho, el remoto actual ya lo es.
- La sección 10 dice que el control de cambios "queda escrito en la agenda y en la ficha", pero hay tres fichas (Drive, ClickUp, Logseq) y solo para la tabla de documentos se dice cuál manda.
- Ninguno de los ocho criterios de la sección 20 verifica la prueba 1. El criterio 7 cubre la prueba 2. Falta algo como "una persona distinta del DT reconstruyó el estado de INV-01 solo con Drive y ClickUp".

**G6. El plan de diez semanas no es realista y concentra todo en el DT.** Sección 17.
- De las 40 tareas con ID, el DT es responsable único de 27 y comparte otras 6. En el mismo periodo, el DT construye y prueba el repo en tres PC (F1), arma Drive y ClickUp (F2), programa y depura el hub (F3), hace la búsqueda de literatura, las fuentes y las notas verificadas (F4-3 a F4-5), sistematiza el protocolo (F4-6) y valida el análisis (F4-9), además de dirigir el área.
- El piloto en sí (protocolo aprobado, tres ensayos de isotermas con su equilibrio, análisis, informe aprobado, cierre con lecciones aprendidas) es un proyecto de investigación completo. F6-4 agrega además abrir un segundo proyecto.
- Hay una contradicción interna: "las fechas se fijan hacia atrás desde la fecha de entrega del piloto, con dos semanas de holgura" y al mismo tiempo "duración estimada: diez semanas". Si la fecha se fija hacia atrás, la duración sale del cálculo, no es un dato de entrada; y F0-6 todavía no ha fijado esa fecha.
- **Orden de fases.** La fase 1 (capa del DT, con "una semana sin conflictos de fusión" en F1-5) va antes de la fase 2 (el sistema base del equipo). Según el principio rector, la capa del DT es la parte opcional; el equipo debería tener Drive, ClickUp y procedimientos primero.

### Importantes: generan retrabajo o fallas parciales

**I1. Las instrucciones no reflejan el estado real del repositorio.** Etapas 1 y 7 de las instrucciones.
El repositorio ya existe: rama `master`, un commit "Create .gitattributes" hecho desde la web de GitHub, `.gitattributes` con `* text=auto` (no fuerza LF) y un remoto `origin` en una cuenta personal de GitHub. La etapa 1 manda `git init -b main` y la etapa 7, `gh repo create ... --source=. --remote=origin --push`. Ese comando va a fallar porque el remoto ya existe, o va a crear un segundo repositorio. Las instrucciones deben partir del estado actual: renombrar o conservar la rama, reemplazar `.gitattributes`, confirmar que el remoto existente es privado y decidir F0-1 antes de empujar.

**I2. El verificador falla con los archivos que genera la etapa 5.** Etapa 1 (`verificar_repo.py`) y etapas 5 y 7.
El verificador "recorre el repo" y falla si encuentra extensiones prohibidas, y solo ignora `.git/` y `logseq/`. La etapa 5 deja `.docx`, `.xlsx` y `.pptx` en `salida_plantillas/` dentro del árbol de trabajo. En la etapa 7, paso 1, el verificador falla. Debe revisar solo los archivos versionables (`git ls-files --cached --others --exclude-standard`) o ignorar lo que está en `.gitignore`.

**I3. Congelar los datos crudos depende de un mecanismo de Drive que la propuesta no describe.** Secciones 6, 8, 9 y 12; F4-8.
Drive no tiene "carpeta de solo lectura" para quien ya es editor por herencia. Desde febrero de 2025 existen las carpetas de "acceso limitado", que cortan la herencia para que solo accedan las personas añadidas directamente (verificado en la documentación de la API de Drive). Con eso se puede congelar: cortar la herencia y volver a añadir al equipo como lector. Pero el dueño (la cuenta del área, y con ella el hub) sigue pudiendo editar, y no verifiqué que esté disponible igual en cuentas de consumo. El procedimiento "Congelar los datos crudos" tiene que decir exactamente cómo se hace, y la prueba de los tres minutos se debe medir con ese procedimiento.

**I4. Las convenciones de la sección 5 tienen huecos que el hub y la tabla de documentos necesitan.**
- Entregable `INV-01-B1`: no se define qué es la "letra del bloque" ni qué bloques existen. La etapa 4 propone bloques "protocolo, datos, análisis, informe", lo que sugiere que la "B" es una letra fija.
- Documento `INV-01-D012`: no se dice quién asigna el número ni si va en el nombre del archivo. Sin eso, F3-4 ("llenar la tabla de documentos recorriendo las carpetas") no puede deducir id, tipo, etapa ni versión de un archivo cualquiera.
- Registros de rutina de Calidad: la sección 5 dice que llevan identificador, pero no da su formato.
- Abrir proyectos con el hub (F3-3): la regla "el nombre empieza con el código del proyecto" (sección 8) no aplica a un proyecto que todavía no tiene código.

**I5. Hay inconsistencias sobre dónde escriben los agentes y en qué sentido va la tabla de documentos.** Secciones 2, 6, 11 y 14; `AGENTS.md`, punto 6.
- La sección 6 limita la escritura de los agentes a `Analisis/`, `Entregables/`, `Seguimiento/` y `Gerencia/`. Pero el DT publica la ficha espejo en la raíz del proyecto (sección 2), sube PDF a `Fuentes/` (sección 11, etapas 2 y 3) y la tabla de documentos está en la raíz. Hay que decidir si eso lo hace el DT a mano o se amplían los permisos.
- La tabla de "las dos caras" dice que la copia CSV de la tabla de documentos se "trae en cada sesión". La rutina de `AGENTS.md` (instrucciones, sección 5, punto 6) dice que se actualiza "al cerrar". La sección 6 de las instrucciones excluye la sincronización automática, así que no está claro cómo se hace a mano ni en qué sentido. Si el DT redacta documentos en el repo con ID propios, puede haber dos fuentes asignando números `D`.
- `Gerencia/` es una carpeta "privada" (sección 6), pero los agentes escriben ahí. Eso choca con la regla de la sección 16 sobre información sensible.

**I6. Las cuotas de Apps Script se quedan cortas con el diseño completo.** Secciones 8 y 17 (F3-3, F3-4).
Con una cuenta de consumo, los disparadores tienen un tope de 90 minutos de ejecución al día (verificado). Cada 10 minutos son 144 ejecuciones: en promedio, unos 37 segundos por ejecución. Consultar tres listas paginando (la API no permite excluir por etiqueta, así que hay que traer todas las tareas abiertas y filtrar del lado del script; verificado) y recorrer carpetas de Drive para F3-4 puede pasar ese presupuesto a medida que crezca el contenido. Además, `DriveApp` no copia carpetas completas: hay que copiar recursivamente subcarpetas y archivos, lo que suma tiempo. La etapa 6 no pide medir ni limitar el tiempo de ejecución. Recomiendo una revisión cada 15 minutos, `date_updated_gt` para traer solo lo reciente, y dejar F3-4 en un disparador diario aparte.

**I7. El criterio 8 ("costo en licencias cero") contradice la capa del DT.** Secciones 4, 14 y 20.
Claude Code y Codex requieren suscripción de pago o API, y Elicit y Litmaps tienen planes gratuitos limitados. Si el DT las paga de su bolsillo, el costo no es cero sino oculto, y crea otra dependencia personal. El criterio debería decir "cero en licencias para el equipo" y declarar el costo de la capa del DT.

**I8. La carga de reportes y reuniones es alta para cuatro personas.** Secciones 10 y 13.
Hay seguimiento quincenal por entregable con agenda anotada, reporte quincenal escrito de cada líder, reporte mensual de línea o proyecto, reporte mensual del área, registro de riesgos, y además el estado y la bitácora en ClickUp. La misma información se escribe tres o cuatro veces. La sección 18 identifica "el equipo no adopta los registros" como riesgo, pero esta carga es justamente su causa más probable. El reporte quincenal escrito puede salir de ClickUp (semáforo y comentarios) y de la agenda anotada.

### Moderados

**M1. Logseq sobre el repo: posibles conflictos con archivos que no son páginas.** Sección 14; etapas 1 a 4 de las instrucciones.
Hasta donde sé (no lo verifiqué), un grafo de Logseq en modo archivos indexa los `.md` de toda la carpeta, no solo `pages/` y `journals/`. Entonces `docs/*.md`, `AGENTS.md`, `README.md` y los `README.md` de cada proyecto (con nombres repetidos) aparecerían como páginas, con formato que no es de bloques. La solución habitual es `:hidden` en `logseq/config.edn`, pero las instrucciones prohíben crear ese archivo y no piden ajustarlo después. Además, nombrar el archivo `INV-01.md` con `title::` distinto puede hacer que `[[INV-01]]` y `[[INV-01 Isotermas en suelo]]` no apunten a la misma página. Hay que probarlo en F1-3 antes de escribir muchas páginas. También falta una regla operativa: cerrar Logseq antes de `git pull`, porque Logseq reescribe archivos mientras está abierto.

**M2. Las plantillas de la etapa 5 no reproducen las carpetas modelo de la sección 9.** El modelo de proyecto de la sección 6 tiene `Fuentes/`, `Desarrollo/`, `Analisis/`, `Entregables/`, `Seguimiento/`, `Administrativo/` y `Cierre/`. La etapa 5 solo genera `Ensayos/`. Falta la "hoja de cálculo" del modelo de ensayo (sección 9). Además, las carpetas vacías (`datos_crudos/`, `fotos/`) pueden perderse al subirlas por la web de Drive (no verificado). Conviene que el README de la salida diga cómo subirlas.

**M3. Las cifras de tiempo no coinciden entre documentos.** La prueba 2 de la sección 2 habla de "tres minutos"; la etapa 2 de las instrucciones habla de "menos de cinco minutos". El hub corre "cada 5 a 10 minutos" (sección 8) y la etapa 6 dice 10.

**M4. Varios supuestos de la sección 7 son correctos pero incompletos.** El plan gratuito permite 5 espacios (verificado). Hoy alcanza, pero con un espacio por línea o pruebas adicionales se agota. El límite de MCP es de 100 llamadas por persona en una ventana móvil de 24 horas, no por día calendario, y aplica si no se tiene el complemento "Everything AI" (verificado). La idea de "agentes al cierre de la sesión" es sensata; conviene escribir en `AGENTS.md` un presupuesto por sesión (por ejemplo, 30 llamadas).

**M5. Duplicar la propuesta en diez documentos crea dos fuentes de verdad.** Etapa 2 de las instrucciones. La propuesta se mueve a `docs/` y se reparte en diez documentos "que puedan leerse solos". Desde ese momento, un cambio de diseño hay que hacerlo en dos lugares. Hay que declarar cuál manda después de la etapa 2; propongo que manden los documentos derivados y que la propuesta quede como histórico.

### Calidad de `INSTRUCCIONES_AGENTE.md` como encargo

Además de I1, I2, M2, M3 y M5:

- **Criterios de terminado que no se pueden verificar.** Etapa 2: "cada documento debe poder leerse solo". Etapa 6: "el README permite desplegarlo y probarlo sin más ayuda". Etapa 3: "usan las convenciones". El agente no puede comprobar ninguno. Conviene reemplazarlos por listas de chequeo: secciones obligatorias en cada documento, y un README del hub con pasos numerados, propiedades listadas una por una y casos de prueba con el resultado esperado.
- **El criterio de la etapa 6 no menciona las pruebas.** "El script cubre los cinco puntos" es una inspección, no una prueba. Como no hay despliegue, se le puede pedir al agente que separe la lógica pura (validar el nombre, calcular el consecutivo, armar el identificador) en funciones con pruebas locales (por ejemplo, un archivo `.js` que se ejecute con Node, o pruebas equivalentes en Python), lo que sí se puede verificar.
- **Supone acceso web sin confirmarlo.** "Verifica contra la documentación oficial" (etapa 6) da por hecho que el agente tiene búsqueda web. Debería decir qué hacer si no la tiene: marcar cada llamada como no verificada en el README.
- **Hay que elegir entre G1 y la etapa 5** (generar `.xlsx` o hojas de Google) antes de llegar a esa etapa. Si no, el agente escribe un hub que no puede escribir en los archivos que él mismo generó.
- **El orden de etapas es razonable**, con una excepción: la etapa 6 (hub) debería ir justo después de `procedimientos.md` de la etapa 2, o al menos revisarse contra él. La etapa 6 ya lo pide ("si no coinciden, corrige el que esté mal"), pero eso modifica la etapa 2 después de cerrada y su commit.
- La regla "No crees `GEMINI.md`: en Antigravity tendría prioridad sobre `AGENTS.md`" es una afirmación sobre una herramienta concreta que no verifiqué. Que el agente no cree el archivo no causa daño, pero no se debe tomar como un hecho comprobado.

## Supuestos verificados y no verificados

Verificados en esta sesión contra documentación oficial:

| Supuesto | Resultado | Fuente |
|---|---|---|
| ClickUp gratuito, 60 MB de almacenamiento | Correcto; solo cuentan los adjuntos | clickup.com/pricing |
| Campos personalizados con usos limitados que no se renuevan | Correcto: los usos son acumulativos y no se reinician; en el plan gratuito figuran como "prueba", sin cifra | clickup.com/pricing |
| Todo invitado puede editar | Correcto: los invitados tienen permisos completos que no se pueden cambiar | clickup.com/pricing |
| Límite de espacios | No figura en la propuesta: son 5 espacios | clickup.com/pricing |
| 100 solicitudes por minuto a la API | Correcto: por token, en el plan gratuito | developer.clickup.com/docs/rate-limits |
| 100 llamadas diarias por persona para MCP | Casi correcto: son 100 por persona en una ventana móvil de 24 horas, sin el complemento "Everything AI" | developer.clickup.com (MCP server) |
| Consultar tareas sin la etiqueta "estructurado" | La API no permite excluir por etiqueta; hay que filtrar del lado del cliente; 100 tareas por página; excluye cerradas por defecto | developer.clickup.com/reference/gettasks |
| Cuotas de Apps Script | Cuenta de consumo: 90 minutos al día de disparadores, 6 minutos por ejecución, 100 destinatarios de correo al día, 20.000 URL Fetch al día | developers.google.com/apps-script/guides/services/quotas |
| Carpeta en solo lectura en Drive | Posible con "acceso limitado" (desde febrero de 2025), cortando la herencia; el dueño conserva acceso. No verifiqué que esté disponible igual en cuentas de consumo | developers.google.com/drive/api/guides/limited-expansive-access |

No verificados (conocimiento propio o supuestos que hay que comprobar):

- Que las relaciones entre tareas cuenten como uso de campo personalizado en ClickUp.
- Que Google no publique Drive para escritorio en Linux (ampliamente conocido; no lo comprobé).
- Que `SpreadsheetApp` no pueda editar `.xlsx` alojados en Drive y que `DriveApp` no copie carpetas recursivamente (conocimiento de la API, no comprobado hoy).
- Que en "Mi unidad" de consumo los archivos subidos por otros sigan siendo de quien los sube, y la cuota gratuita de 15 GB compartida con Gmail.
- Que Logseq indexe todos los `.md` de la carpeta del grafo y cómo interactúa `title::` con el nombre de archivo; también el estado del modo archivos frente a la versión con base de datos.
- Que `GEMINI.md` tenga prioridad sobre `AGENTS.md` en Antigravity; que `CLAUDE.md` con `@AGENTS.md` funcione como importación en Claude Code (sé que es así, pero no lo comprobé hoy).
- Que la subida web de carpetas a Drive conserve las subcarpetas vacías.
- Costos de Claude Code, Codex, Elicit y Litmaps.

## Recomendaciones priorizadas

### Antes de empezar (bloqueantes)

1. **Decidir el formato de los registros (G1).** Mi propuesta: los registros que toca el hub (registro de ensayos, tabla de documentos, inventario) son Google Sheets nativos; los entregables siguen en Word, Excel y PowerPoint. Hay que ajustar la tabla de la sección 2, la sección 9 y la etapa 5 (que genere `.xlsx` que se conviertan al subirlos, o que el README de `hub/` los cree como Sheets).
2. **Agregar una fase 0 de gobierno (G3, G4).** Tareas nuevas: "F0-0: aprobación escrita de gerencia y TI sobre plataformas, cuentas y uso de IA", y adelantar F0-4 como condición previa a cualquier uso de agentes con datos de la empresa. Hay que evaluar y justificar por escrito por qué no se usa SharePoint o OneDrive como base, o pedir una unidad compartida de Workspace. Si se sigue con la cuenta de consumo, agregar una tarea mensual de transferencia de propiedad o copia, y medir la cuota de 15 GB.
3. **Escribir el contrato del hub antes de programarlo (G2, I6).**
   - El procedimiento manual termina poniendo la etiqueta "estructurado".
   - El hub reconoce nombres que ya tienen identificador `-E##` y no los vuelve a procesar.
   - El consecutivo se calcula de una sola fuente: el registro, verificado contra las carpetas.
   - El ID de la tarea de ClickUp se guarda en el registro, y antes de crear algo se busca ese ID.
   - Los avisos de error se agrupan, con un máximo de un correo por tarea al día.
   - Se usa `date_updated_gt` para traer solo lo reciente y se mide el tiempo de ejecución contra el tope de 90 minutos.
4. **Corregir las instrucciones según el estado real del repo (I1, I2).** Partir del repo y el remoto existentes, decidir la rama (`master` o `main`), reemplazar `.gitattributes` por `* text=auto eol=lf`, resolver F0-1 antes de empujar, y hacer que el verificador revise solo los archivos versionables.
5. **Reordenar y recortar el plan (G6).** Primero la fase 2 (sistema base y procedimientos), probada con el equipo; después la fase 1 (capa del DT) en paralelo con la fase 3. Fijar la fecha con F0-6 y dejar que la duración salga del cálculo hacia atrás. Separar el "piloto del sistema" (abrir, registrar, congelar, reportar) del "proyecto INV-01" completo, y mover F6-4 fuera del piloto. Dar a cada tarea del DT una estimación en horas, para que la carga se vea.
6. **Cerrar la prueba 1 (G5).** La ficha que manda es la de Drive, con todos los campos que el equipo necesita; Logseq agrega notas del DT, no campos de gestión. Agregar a la sección 20 un criterio: "una persona distinta del DT reconstruyó el estado completo de INV-01 usando solo Drive y ClickUp".

### Durante la construcción

7. Completar las convenciones (I4): letra de bloque, quién asigna los `D###` y si van en el nombre del archivo, formato de los registros de rutina, y cómo abre proyectos el hub.
8. Escribir el procedimiento concreto de congelado con "acceso limitado" y probarlo en una cuenta de consumo antes de F4-8 (I3).
9. Resolver los permisos de escritura de agentes y el sentido de la tabla de documentos (I5): una sola frase en la sección 2 y en `AGENTS.md`.
10. Probar Logseq con el repo real en F1-3 (M1) y, si indexa `docs/`, ajustar `:hidden` después de que Logseq genere `config.edn`. Agregar la regla de cerrar Logseq antes de `git pull`.
11. Reemplazar los criterios no verificables de las instrucciones por listas de chequeo, y pedir pruebas locales de la lógica pura del hub.
12. Igualar las cifras (tres o cinco minutos; 5, 10 o 15 minutos) y completar la etapa 5 con todas las subcarpetas del modelo de proyecto (M2, M3).

### Puede esperar al final del piloto

- F3-4 (tabla de documentos automática) y los recordatorios de verificación de equipos.
- La regla 1:3:25 y el reporte mensual por línea: en el piloto basta con el reporte del área.
- Las prácticas opcionales de la sección 14 (sumas de verificación, versiones de librerías, etiquetas de git).
- rclone en Linux: la web basta mientras tanto.
- Simplificar la cadencia de reportes (I8), según lo que salga de F6-2.
- Corregir el criterio 8 para que diga "cero en licencias para el equipo" y declarar el costo de la capa del DT (I7). Es un cambio de redacción y se puede hacer en cualquier momento, pero debería quedar antes del informe a gerencia.
