# Evaluación crítica del sistema de gestión QRDI

Evaluación independiente de `PROPUESTA.md` (v2, 2026-12-04) e `INSTRUCCIONES_AGENTE.md`.

---

## 1. Veredicto

La propuesta tiene una arquitectura conceptual bien pensada y una madurez poco común al separar el flujo operativo del equipo (sin código) del entorno técnico del director técnico (DT), pero **no es viable tal como está escrita sin corregir antes varios errores técnicos bloqueantes y una sobrecarga organizacional severa**. Cuatro piezas críticas del diseño fallan al contrastarlas con el comportamiento real de Google Drive y Google Apps Script (el hub no puede escribir en archivos `.xlsx`, Drive web no permite copiar carpetas manualmente, una cuenta gratuita de "Mi unidad" no garantiza propiedad institucional ni congelamiento real de datos crudos, y el plan asume tareas inconsistentes entre la propuesta y las instrucciones del agente). Además, el cronograma de diez semanas concentra el 86 % de las tareas en el DT y duplica fuentes de verdad en tres sistemas, poniendo en riesgo tanto la adopción del equipo como el principio rector de no depender de una sola persona.

---

## 2. Fortalezas

- **Principio rector claro y verificable (`PROPUESTA.md` § 2):** La tabla de "las dos caras" y las dos pruebas de degradación (sustitución del DT y fallo del hub) son un excelente filtro de diseño.
- **Disciplina contra la microgestión y el sobrealcance (`PROPUESTA.md` §§ 7, 8, 10, 18):** Limitar ClickUp a proyectos, entregables, ensayos y gestiones (sin microtareas), limitar el hub a trabajo mecánico sin criterio, y adoptar el enfoque ligero de Paprica (semáforo con rojo como petición de ayuda, agenda anotada en lugar de acta, cronograma hacia atrás con holgura) es acertado para un equipo de cuatro personas.
- **Buen rigor científico-técnico en datos e IA (`PROPUESTA.md` §§ 12, 14):** Prohibir números generados en chat por LLM ("el script produce el número"), definir criterios de aceptación/exclusión antes del ensayo, no borrar filas excluidas y exigir verificación de notas de literatura contra el PDF son prácticas sólidas.
- **Buena ingeniería del encargo en `INSTRUCCIONES_AGENTE.md` (§§ 2, 3, 6):** Explicitar los "dos errores fáciles de cometer", listar explícitamente "lo que no entra en este trabajo", prohibir inventar datos del piloto (`docs/pendientes.md`) y trabajar con commits por etapas reduce mucho el riesgo de que un agente desborde el alcance.
- **Portabilidad básica prevista (`PROPUESTA.md` § 5; `INSTRUCCIONES_AGENTE.md` § 4):** Reglas de nombres sin tildes/espacios/colisiones de mayúsculas, LF en `.gitattributes`, `core.longpaths`, rutas relativas y separación de `config.local`.

---

## 3. Problemas ordenados por gravedad

### Críticos (bloquean la ejecución o rompen el principio rector)

#### C1. El hub en Google Apps Script no puede escribir en archivos `.xlsx`
- **Origen:** `PROPUESTA.md` §§ 1, 4, 8, 9, 17 (F3-1, F3-4); `INSTRUCCIONES_AGENTE.md` Etapas 5 y 6.
- **Descripción:** La Etapa 5 genera `Tabla_de_documentos.xlsx`, `Registro_de_ensayos.xlsx` e `Inventario.xlsx` con `openpyxl` para subirlos a `_PLANTILLAS/` en Drive. Luego, el hub en Apps Script (Etapa 6, F3-1, F3-4) debe abrir esos registros y agregar filas automáticamente. Sin embargo, **`SpreadsheetApp.openById()` solo funciona sobre Google Sheets nativos**, no sobre archivos `.xlsx`. Manipular `.xlsx` sin convertirlos desde Apps Script requeriría descomprimir/modificar XML manualmente (frágil y capaz de romper validaciones).
- **Por qué importa:** Bloquea la Fase 3 completa. Hay que decidir antes de empezar si los registros vivos (`Tabla de documentos`, `Registro de ensayos`, `Inventario`) serán **Google Sheets nativos** (convertidos al subirse en F2-2) y reservar `.xlsx` solo para análisis y datos de laboratorio.

#### C2. Google Drive web no permite copiar carpetas: falla el procedimiento manual y la prueba #2 del principio rector
- **Origen:** `PROPUESTA.md` §§ 2 (prueba #2), 6, 9 (paso 4 de "abrir un ensayo a mano"), 17 (F2-6), 20 (criterio 7); `INSTRUCCIONES_AGENTE.md` Etapas 2 y 6.
- **Descripción:** La documentación oficial de Google Drive confirma que **no se pueden copiar carpetas en la interfaz web, solo archivos**. El paso 4 del procedimiento manual (*"Copiar la carpeta modelo de ensayo dentro de `Ensayos/`"*) es imposible tal como está redactado para alguien que usa Drive en el navegador (incluido el PC compartido de § 15). En una carpeta de proyecto (~10 subcarpetas y 5 archivos), replicarla manualmente archivo por archivo excede con creces los "tres minutos" de § 2 y propicia errores. Además, en Apps Script `DriveApp.Folder` tampoco tiene `makeCopy()`: el hub debe programar copia recursiva.
- **Por qué importa:** Rompe directamente la prueba #2 del principio rector (§ 2), bloquea F2-6 y hace inviable el criterio de éxito 7 (§ 20) si no se reescribe el procedimiento manual (crear carpeta + subcarpetas + copiar archivos, o usar copia local con Drive para escritorio donde esté instalado).

#### C3. "Congelar `datos_crudos/` en solo lectura" y "propiedad de la cuenta del área" no funcionan como se asume en una cuenta Google gratuita
- **Origen:** `PROPUESTA.md` §§ 6 (líneas 89, 125), 8 (línea 185), 9 (línea 209), 12 (línea 287), 17 (F4-8), 18, 20 (criterio 8).
- **Descripción:** Si la cuenta del área es una cuenta Google personal gratuita (criterio 8: costo cero), usa **Mi unidad (`My Drive`)**, no Unidades compartidas (*Shared Drives* de Google Workspace). Eso acarrea tres fallos graves:
  1. **Propiedad de archivos:** Todo archivo o foto subido por un analista desde su cuenta o celular pertenece al **analista**, no a la cuenta del área, y consume su cuota personal. Si el analista se va y se borra su cuenta, los datos desaparecen — lo que invalida la mitigación de § 18 (*"Archivos de Drive a nombre de cuentas personales"*).
  2. **Imposibilidad de bloquear al dueño:** Aunque se cambien los permisos de la carpeta `datos_crudos/`, el analista que subió el archivo sigue siendo su propietario y puede editarlo o borrarlo.
  3. **Permisos de subcarpetas (`expansive access`):** Google Drive ya no permite degradar permisos heredados directamente en una subcarpeta ni aplicar `contentRestrictions` (`readOnly`) a carpetas. Para restringir `datos_crudos/` hay que activar **acceso limitado** (`inheritedPermissionsDisabled = true`) y reasignar permiso `reader`. Esto solo se puede activar desde web en PC (no en móvil), no está disponible en `DriveApp` (el hub requiere **Advanced Drive Service / Drive API v3**), y la líder de calidad en F4-8 no podrá hacerlo salvo que tenga permiso para cambiar permisos como editora o acceso a la cuenta del área.
- **Por qué importa:** Compromete la integridad y preservación de los datos crudos de laboratorio, pilar de un área de Calidad e I+D.

#### C4. Contradicciones internas entre `PROPUESTA.md` e `INSTRUCCIONES_AGENTE.md` que harán fallar al agente
- **Origen:** `PROPUESTA.md` §§ 6, 8, 9, 14, 17; `INSTRUCCIONES_AGENTE.md` Etapas 1, 5, 6, 7 y § 7.
- **Contradicciones concretas:**
  1. **Verificador vs. `salida_plantillas/` (bloquea Etapa 7):** `scripts/verificar_repo.py` (Etapa 1) solo ignora `.git/` y `logseq/`, y falla ante extensiones prohibidas (Office). En Etapa 5 se generan `.xlsx/.docx/.pptx` en `salida_plantillas/` (dentro del árbol del repo, aunque en `.gitignore`). En Etapa 7 se vuelve a ejecutar el verificador: **fallará por los archivos de `salida_plantillas/`** (y por un posible `.venv/`).
  2. **Columnas inexistentes para Etapa 5:** Etapa 5 afirma *"Las columnas de cada hoja están en la sección 9 de la propuesta"*, pero § 9 solo define columnas para `Tabla de documentos`, `Registro de ensayos` e `Inventario`. No define columnas para `Entregables_y_roles.xlsx`, `Registro_de_riesgos.xlsx` ni `Registro_del_ensayo.xlsx` (tampoco estructura de `Acta_de_cierre.docx` ni `Informe.docx`). Esto choca con la regla de § 3 (*"no inventes"*).
  3. **Carpeta modelo de Proyecto incompleta en Etapa 5:** `PROPUESTA.md` §§ 6 y 9 incluyen 8 subcarpetas en la plantilla de proyecto (`Fuentes/`, `Desarrollo/`, `Ensayos/`, `Analisis/`, `Entregables/`, `Seguimiento/`, `Administrativo/`, `Cierre/`), pero Etapa 5 solo genera `Ensayos/`. Además, § 9 lista *dos* hojas en la plantilla de ensayo (`hoja de registro del ensayo, hoja de cálculo`), mientras Etapa 5 genera solo una (`Registro_del_ensayo.xlsx`).
  4. **Comportamiento divergente del hub y del procedimiento manual:**
     - Consecutivo: `PROPUESTA.md` § 9 (paso 2) lo calcula desde el **registro de ensayos**; `INSTRUCCIONES_AGENTE.md` Etapa 6 lo calcula desde las **carpetas existentes**. Dos fuentes de verdad garantizan colisiones.
     - Tabla de documentos: `PROPUESTA.md` § 8 (paso 5) exige que el hub agregue la fila **también en la tabla de documentos**; `INSTRUCCIONES_AGENTE.md` Etapa 6 y el procedimiento manual (§ 9) lo omiten.
  5. **Estructura del repo:** `INSTRUCCIONES_AGENTE.md` Etapa 1 añade `recursos/` y `gestion/informes/`, ausentes en `PROPUESTA.md` § 14 y sin uso definido en el resto de etapas.
  6. **Pasos finales mal ordenados (`INSTRUCCIONES_AGENTE.md` § 7):** Indica al DT como siguientes pasos *"abrir el repo en Logseq, subir las plantillas a Drive y desplegar el hub"*, saltándose F0-2 a F0-6, F2-1, F2-3, F2-4, F2-5 y F2-6 (¡manda desplegar el hub antes de crear ClickUp y probar el procedimiento manual!).

---

### Altos (comprometen la adopción, operación o seguridad)

#### A1. Sobrecarga del DT, cuello de botella y plan de 10 semanas irrealista
- **Origen:** `PROPUESTA.md` §§ 3, 11, 14, 17 (F0-1 a F6-5).
- **Descripción:** En el plan de § 17, el DT es responsable único de **23 de 35 tareas** y corresponsable de otras **7** (**86 % del plan**). Al mismo tiempo, las 10 semanas con 2 semanas de holgura dejan **8 semanas efectivas** para: cerrar decisiones de gobierno (F0), construir el repo y estabilizarlo una semana sin conflictos en 3 PCs (F1), montar Drive/ClickUp/inventario y validar procedimientos manuales (F2), desplegar y depurar 4 módulos del hub (F3), ejecutar completo el piloto científico INV-01 —búsqueda bibliográfica, notas verificadas, protocolo v1.0, ≥3 ensayos de isotermas en suelo, congelado, análisis Excel + script validador, informe aprobado, seguimientos quincenales— (F4), emitir reportes y respaldo (F5), cerrar INV-01, ajustar el sistema y abrir un segundo proyecto (F6).
- **Por qué importa:** En un equipo de 4 personas con operación diaria en planta/laboratorio, ese calendario es inviable incluso sin imprevistos de compras o reactivos. Además, si el DT se satura administrando el sistema, el equipo percibirá burocracia sin retorno y abandonará los registros.

#### A2. Incumplimiento parcial de la prueba #1 del principio rector y triple fuente de verdad
- **Origen:** `PROPUESTA.md` §§ 2, 7, 11, 14, 18.
- **Descripción:** La prueba #1 (§ 2) exige que si llega otro director que no programa o desaparece el PC del DT, el equipo siga igual. Sin embargo, en § 11 y § 14 **la ficha completa del proyecto, las notas de literatura verificadas, los borradores de protocolos/informes y los scripts validadores viven exclusivamente en el repo git/Logseq del DT**. Un nuevo director no programador perdería en la práctica la memoria técnica y científica del área. En paralelo, la ficha del proyecto se mantiene en **tres lugares** (Logseq, Word en Drive y descripción de ClickUp), y la tabla de documentos en **dos** (Drive y CSV en el repo), sin sincronización automática (`INSTRUCCIONES_AGENTE.md` § 6).
- **Por qué importa:** Las copias "espejo" mantenidas manualmente divergen en cuestión de semanas, erosionando la confianza en cuál es la versión vigente.

#### A3. Defectos de diseño del hub: spam cada 10 minutos, falta de idempotencia real y paginación/cuotas
- **Origen:** `PROPUESTA.md` § 8, § 17 (F3-1 a F3-4); `INSTRUCCIONES_AGENTE.md` Etapa 6.
- **Descripción:**
  - **Spam en tareas mal nombradas:** Etapa 6 (punto 4) indica dejar un comentario pidiendo corregir el nombre y "no hacer nada más". Con trigger cada 10 minutos (144 ejecuciones/día), una tarea mal nombrada un viernes generará >400 comentarios repetidos durante el fin de semana (y si envía correo de error, agotará la cuota de **100 correos/día** de una cuenta Gmail gratuita). Falta una etiqueta como `nombre-invalido` o registro de estado en `PropertiesService` para avisar una sola vez.
  - **Falta de idempotencia ante fallos parciales:** Crear carpeta, escribir fila, renombrar tarea, comentar y etiquetar `estructurado` no es atómico. Si falla tras crear la carpeta o renombrar, la siguiente ejecución volverá a procesar la tarea sin etiqueta y creará otro consecutivo (`E05`). El hub necesita registrar el `task_id` de ClickUp y comprobar antes si ya existe carpeta/fila para esa tarea.
  - **Paginación y filtros de API ClickUp:** `GET /api/v2/list/{list_id}/task` pagina de a 100 (`page=0...`), excluye cerradas y no filtra por ausencia de etiqueta (`tags[]` solo incluye). El script debe paginar explícitamente.
  - **Cuota de ejecución de Apps Script (90 min/día en cuenta gratuita):** Cuando F3-4 recorra recursivamente carpetas de Drive para llenar la tabla de documentos, correrlo cada 5–10 minutos puede agotar los 90 min/día de triggers. Debe ir en un trigger separado de menor frecuencia (p. ej. horario o diario) o usar consultas `modifiedTime` vía Drive API.
  - **Cuenta del token de ClickUp (`F0-3`):** En Free Forever, un *guest* no puede ver Spaces ni crear/editar etiquetas. El token personal (`pk_...`) usado por el hub debe pertenecer a un **Miembro** (idealmente una cuenta miembro dedicada del área), y los comentarios del hub aparecerán firmados por esa cuenta.

#### A4. Riesgo de confidencialidad, propiedad intelectual y gobernanza TI sin validación corporativa
- **Origen:** `PROPUESTA.md` §§ 4, 15, 16, 17 (F0-4, F0-5), 18.
- **Descripción:** En una empresa de fertilizantes, I+D maneja formulaciones, materias primas y resultados propios. La propuesta mezcla una cuenta gratuita de Google Drive, ClickUp gratuito, GitHub (posiblemente personal), **dos PC Linux personales del DT** con el repo clonado (§ 15), y múltiples herramientas de IA externas (Claude Code, Codex, Antigravity, Gemini Notebook, Elicit, Litmaps) — sin incluir aprobación de Gerencia o TI en Fase 0. Además, los "permisos de los agentes sobre Drive" (§ 6, línea 128) son solo una regla de texto en `AGENTS.md`, no un control técnico real: si el agente accede por Drive de escritorio con la cuenta del DT, técnicamente puede modificar o borrar cualquier carpeta donde el DT sea editor.
- **Por qué importa:** Si la empresa ya dispone de **OneDrive/SharePoint** (§ 4, § 16), introducir nubes gratuitas externas y PC personales sin respaldo explícito de Gerencia/TI expone al área a incidentes de seguridad o a tener que desmantelar el sistema después del piloto.

#### A5. Riesgo operativo por cuota de 15 GB en Google gratuito y fragilidad de la "cuenta del área"
- **Origen:** `PROPUESTA.md` §§ 6, 16, 17 (F0-2), 20 (criterio 8).
- **Descripción:** Una cuenta personal gratuita de Google solo tiene **15 GB** compartidos entre Drive, Gmail y Fotos. Al llenarse, Google bloquea subidas, ediciones y **el envío/recepción de correos en Gmail** (lo cual deja ciego al sistema de alertas del hub). Además, en cuentas gratuitas la recuperación y el 2FA suelen atarse al teléfono de una persona (frecuentemente el DT), creando un punto único de fallo si no se planifica acceso de recuperación institucional.

---

### Medios (vacíos de diseño, fricciones operativas y mejoras necesarias en `INSTRUCCIONES_AGENTE.md`)

#### M1. Fricciones reales de Logseq sobre Git en Windows + Linux
- **Origen:** `PROPUESTA.md` §§ 14, 15, 17 (F1-3 a F1-5); `INSTRUCCIONES_AGENTE.md` §§ 4, Etapa 1, Etapa 3.
- **Descripción:**
  - `INSTRUCCIONES_AGENTE.md` omite indicar qué archivos volátiles dentro de `logseq/` deben ir en `.gitignore` (`logseq/bak/`, `logseq/.recycle/`, cachés locales). Sin excluirlos, sincronizar entre 3 PCs producirá conflictos en F1-5.
  - En Logseq basado en archivos, aunque `title::` permite título distinto al nombre de archivo, **editar el título desde la UI de Logseq renombra el archivo en disco** (introduciendo espacios/tildes y rompiendo `verificar_repo.py`). También crear enlaces `[[Título largo]]` genera archivos con espacios.
  - Logseq está impulsando su versión **DB** (`db.sqlite`), incompatible con el flujo Markdown/git; `docs/instalacion.md` debe advertir explícitamente no migrar el grafo a formato DB.
  - En Linux con `rclone` (§ 15, § 19), los documentos nativos de Google (Sheets/Docs) no se editan directamente como archivos locales en un montaje `rclone`.

#### M2. Vacíos de Calidad y trazabilidad documental
- **Origen:** `PROPUESTA.md` §§ 5, 6, 7, 9, 10, 12.
- **Descripción:**
  - **Registros de rutina de Calidad:** § 5 afirma que tienen identificador para citarlos, pero **no define su formato** en la tabla de convenciones ni indica si figuran en ClickUp o en alguna tabla de documentos.
  - **Formato de entregables (`INV-01-B1`):** § 5 dice *"letra del bloque y número"*, pero nunca explica el catálogo de letras de bloque (¿siempre `B`? ¿o letras por tipo?).
  - **Versionado y obsoletos:** Falta definir dónde quedan las versiones obsoletas al publicar `v1.1` (¿subcarpeta `Obsoletos/` o conviven en `Entregables/`?).
  - **Protección nula en ClickUp Free Forever:** En Free Forever todos los usuarios pueden editar todo y **no es posible proteger ClickUp Docs contra edición ni hacer Docs privados**. El documento `Inicio` (donde viven los procedimientos oficiales, § 7) puede ser editado o borrado accidentalmente por cualquiera; además, no se define si Gerencia entra a ClickUp (si entra, podría ver y editar todo).
  - **Aprobaciones formales:** En calidad, un cambio de estado a "Aprobado" en ClickUp (editable por cualquiera sin rastro inmutable) es débil como registro de aprobación de protocolos o resultados.

#### M3. Defectos de verificación y especificación en `INSTRUCCIONES_AGENTE.md`
- **Origen:** `INSTRUCCIONES_AGENTE.md` Etapas 1, 2, 5, 6, 7.
- **Descripción:**
  - **Criterios de terminado no verificables por el agente:** En Etapa 5 (*"cada uno abre correctamente"* en Office: un agente en consola solo puede re-leer con Python, no comprobar que Excel/Word no muestren avisos de XML dañado por validaciones de `openpyxl`); en Etapa 6 (*"el README permite desplegarlo y probarlo sin más ayuda"* es subjetivo).
  - **Subespecificaciones:** No define el formato ni las claves de `config.local.ejemplo` (Etapa 1), ni la lista exacta de extensiones prohibidas en `.gitignore` y `verificar_repo.py` (Etapa 1), ni contempla actualizar `docs/instalacion.md` tras crear `scripts/requirements.txt` en Etapa 5.
  - **Inexactitud sobre relaciones en ClickUp (`PROPUESTA.md` § 7; `INSTRUCCIONES_AGENTE.md` § 4):** Ambas prohíben relaciones entre tareas bajo la premisa falsa de que consumen campos personalizados (ver sección 4). Aunque pegar enlaces es válido por simplicidad, la restricción técnica citada es incorrecta.

#### M4. Criterios de éxito (§ 20) incompletos o engañosos
- **Origen:** `PROPUESTA.md` § 20.
- **Descripción:**
  - **Criterio 8 ("El costo en licencias fue cero"):** Engañoso porque el sistema depende en la capa del DT de Claude Code, Codex, Antigravity, Elicit, Litmaps y respaldo institucional en OneDrive/SharePoint (§ 4). Debe acotarse a *"costo adicional en licencias para el sistema base y el hub = cero"*.
  - **Criterio 2 ("se encuentra en menos de un minuto"):** Sin protocolo de prueba (quién busca, qué busca, cuántas muestras).
  - **Criterio faltante de adopción/independencia:** Falta verificar la prueba #1 de § 2 (¿puede la líder de calidad o un tercero entender el estado y las bases científicas de INV-01 usando solo Drive y ClickUp, sin abrir Logseq ni el repo?).

---

## 4. Supuestos verificados y no verificados

### Verificados contra documentación oficial

| Supuesto en la propuesta | Resultado | Evidencia oficial consultada |
|---|---|---|
| ClickUp Free Forever tiene 60 MB de almacenamiento (§ 7) | **Verificado** | `help.clickup.com` (Storage limits: 60 MB en Free Forever; una página secundaria aún menciona 100 MB legacy). |
| ClickUp Free Forever tiene usos limitados de campos personalizados que no se renuevan (§ 7) | **Verificado** | `help.clickup.com` y `developer.clickup.com`: 60 usos acumulados en el Workspace; borrar valores no libera usos. |
| En ClickUp Free Forever las relaciones entre tareas cuentan como campos personalizados (§ 7) | **Refutado (inexacto)** | `help.clickup.com` (Custom Fields & Relationships): vincular tareas vía Relationships o Tasks Custom Fields **no** consume los 60 usos (hasta 300 tareas/tarea); solo se bloquean si el Workspace agota los 60 usos con *otros* campos personalizados. |
| En ClickUp Free Forever "todo invitado puede editar" (§ 7) | **Verificado y ampliado** | `help.clickup.com`: tanto miembros como *Free Forever guests* tienen permisos completos (no hay solo lectura ni Docs protegidos/privados). Además, los guests no ven Spaces ni pueden crear/editar etiquetas. |
| ClickUp Free Forever: 100 llamadas MCP/día por persona y 100 req/min API (§ 7) | **Verificado** | `help.clickup.com` y `developer.clickup.com`: 100 llamadas MCP por ventana móvil de 24 h por persona (compartidas entre clientes) y 100 req/min por token en API v2. |
| API v2 de ClickUp para el hub (`INSTRUCCIONES_AGENTE.md` Etapa 6) | **Verificado con matices** | `developer.clickup.com`: `GET /list/{id}/task` pagina de a 100 (`page=0`), excluye cerradas por defecto y filtra por `tags[]` presentes (no por ausencia). Personal token (`pk_...`) no expira. |
| Apps Script (`SpreadsheetApp`) puede abrir y escribir filas en `.xlsx` (Etapas 5–6) | **Refutado** | `developers.google.com` (`SpreadsheetApp` / migración Excel): `SpreadsheetApp.openById()` solo abre Google Sheets nativos; los `.xlsx` deben convertirse vía Drive API primero. |
| Un analista puede "copiar la carpeta modelo" en Drive web (§ 9) y Apps Script copia carpetas | **Refutado** | `support.google.com/drive` (*"You can't copy folders, only files"*) y `developers.google.com` (`Class Folder` no tiene `makeCopy()`; requiere copia recursiva). |
| Pasar `datos_crudos/` a solo lectura y evitar archivos a nombre de cuentas personales en Mi unidad (§§ 6, 8, 12, 18) | **Refutado / Limitado** | `developers.google.com` y `support.google.com/drive`: `contentRestrictions` no aplica a carpetas; el modelo *expansive access* exige *limited access* (`inheritedPermissionsDisabled`, vía Drive API v3 y solo desde web PC); y en Mi unidad el propietario de cada archivo es quien lo sube, no el dueño de la carpeta. |
| Cuotas de Apps Script para triggers y correos (§ 8) | **Verificado** | `developers.google.com/apps-script/guides/services/quotas`: en cuenta gratuita (`gmail.com`), 90 min/día de triggers, 6 min/ejecución, 20,000 URL Fetch/día y 100 destinatarios de correo/día (en Workspace: 6 h/día y 1,500 correos/día). |
| Cuota de almacenamiento de cuenta Google gratuita (§ 6, § 20) | **Verificado** | `support.google.com/accounts`: 15 GB compartidos entre Drive, Gmail y Fotos; al superarse se bloquean subidas/ediciones y correos en Gmail. |
| Google no publica Drive para escritorio en Linux (§ 15) | **Verificado** | `support.google.com/drive`: confirmado, Linux solo vía navegador. |
| Logseq con `title::` en modo archivos sobre git (`INSTRUCCIONES_AGENTE.md` § 4) | **Verificado con matices** | `github.com/logseq/docs`: `title::` desacopla título y archivo en modo archivos, pero editar el título en UI renombra el archivo; la versión Logseq DB (`db.sqlite`) no es compatible con seguimiento archivo por archivo en git. |

### No verificados (dependen del entorno local o información no disponible públicamente)

1. **Precedencia de `GEMINI.md` sobre `AGENTS.md` en Antigravity** (`INSTRUCCIONES_AGENTE.md` Etapa 1, línea 106).
2. **Disponibilidad real de cuentas corporativas:** Si la empresa cuenta con Google Workspace (que daría Shared Drives y cuotas mayores) o solo Microsoft 365 (OneDrive/SharePoint), y por qué no se evaluó SharePoint como base única.
3. **Costos y licencias existentes del DT:** Suscripciones activas de Claude Code, Codex, Antigravity, Elicit, Litmaps y Gemini Notebook.
4. **Políticas internas de TI y propiedad intelectual** sobre uso de cuentas gratuitas externas, PC Linux personales del DT y modelos de IA con información de I+D.
5. **Tiempos reales del piloto INV-01 en laboratorio** (adquisición de reactivos, tiempo de ensayos de isotermas en suelo y disponibilidad del equipo).
6. **Curva de adopción digital del equipo** (líder de calidad y los dos analistas) frente a ClickUp, Google Sheets y nomenclatura estricta.

---

## 5. Recomendaciones priorizadas

### Prioridad 1 — Cambiar ANTES de empezar (bloqueantes)

1. **Resolver la incompatibilidad `.xlsx` vs. Google Sheets (`PROPUESTA.md` §§ 4, 8, 9; `INSTRUCCIONES_AGENTE.md` Etapas 5 y 6):**
   - Declarar explícitamente que los **registros vivos** (`Tabla de documentos`, `Registro de ensayos`, `Inventario`, `Entregables y roles`, `Registro de riesgos`) serán **Google Sheets nativos** en Drive (convertidos al subirse en F2-2, o creados directamente como Google Sheets), dejando `.xlsx` únicamente para archivos de datos crudos y análisis de laboratorio.
2. **Corregir la arquitectura de propiedad y congelamiento de `datos_crudos/` (`PROPUESTA.md` §§ 6, 8, 12, 18):**
   - **Opción preferida (si hay presupuesto mínimo o cuenta Workspace):** Usar una **Unidad compartida (Shared Drive)** de Google Workspace (o evaluar directamente el **SharePoint/OneDrive corporativo** que la empresa ya paga), donde la organización es dueña de todos los archivos y el congelamiento funciona limpiamente.
   - **Si debe mantenerse en cuenta Google gratuita (costo cero):** Aceptar la limitación de `My Drive` y diseñar el congelamiento como: (a) copiar los archivos crudos a una subcarpeta `datos_congelados/` creada y **poseída por la cuenta del área** (mediante el hub con `File.makeCopy()`, que transfiere propiedad a la cuenta del área), (b) aplicar `inheritedPermissionsDisabled = true` vía Drive API v3 y dejar al equipo como `reader`, y (c) generar un hash SHA-256 registrado en `Registro de ensayos`.
3. **Reescribir el procedimiento manual "Abrir un ensayo" y "Abrir un proyecto" sin asumir copia de carpetas en Drive web (`PROPUESTA.md` §§ 2, 9; `INSTRUCCIONES_AGENTE.md` Etapa 2):**
   - Especificar los pasos reales en Drive web (crear carpeta `INV-01-E04`, crear `datos_crudos/` y `fotos/`, copiar el archivo plantilla y moverlo) y comprobar en F2-6 cuánto tarda realmente un analista.
4. **Corregir las contradicciones y trampas en `INSTRUCCIONES_AGENTE.md` antes de pasárselo al agente:**
   - Hacer que `verificar_repo.py` respete `.gitignore` (o ignore explícitamente `salida_plantillas/` y `.venv/`).
   - Definir las columnas faltantes de `Entregables_y_roles.xlsx`, `Registro_de_riesgos.xlsx` y `Registro_del_ensayo.xlsx`, o reducir la Etapa 5 solo a las plantillas ya especificadas en § 9.
   - Completar las 8 subcarpetas en `salida_plantillas/proyecto/` y alinear la plantilla de ensayo (§ 9 vs. Etapa 5).
   - Unificar la regla de consecutivo (fuente única: preferiblemente `Registro de ensayos`, verificando que la carpeta no exista) y decidir si Etapa 6 escribe en `Tabla de documentos` o si eso queda para F3-4.
   - Añadir a Etapa 6: paginación de ClickUp, prevención de spam en tareas mal nombradas (etiqueta `revisar-nombre`), idempotencia por `task_id`, y uso de Drive API v3 si se planea congelamiento.
   - Corregir el orden de "pasos siguientes" en § 7 y ajustar los criterios de terminado de Etapas 5 y 6 para que sean objetivamente verificables por el agente (p. ej. validación programática de apertura/estructura con Python en Etapa 5, y lista de pruebas manuales verificables en Etapa 6).
5. **Validar confidencialidad y arquitectura de cuentas con Gerencia/TI en Fase 0 (`PROPUESTA.md` §§ 15, 16, 17):**
   - Añadir una tarea explícita en Fase 0 para acordar con Gerencia/TI qué datos pueden ir a cuentas gratuitas, PC personales y herramientas de IA (y justificar si usar Drive gratuito + respaldo en SharePoint tiene sentido frente a usar SharePoint directamente).

### Prioridad 2 — Ajustar antes de arrancar el piloto (Fases 1–3)

6. **Eliminar copias "espejo" redundantes (`PROPUESTA.md` §§ 2, 7, 11):**
   - Elegir **una sola fuente de verdad** para la ficha del proyecto (idealmente en Drive como documento vivo al que todos acceden, y en ClickUp solo el enlace + resumen de 3 líneas; en Logseq del DT solo notas de trabajo y enlace a la ficha oficial). Así se cumple realmente la prueba #1 de § 2.
7. **Replanificar el cronograma y repartir carga (`PROPUESTA.md` § 17):**
   - Separar el cronograma de **implementación del sistema** (Fases 0–3, ~4–5 semanas) del cronograma del **piloto científico INV-01** (Fases 4–6, sujeto a tiempos reales de laboratorio y compras). Delegar más tareas de Fase 2 (inventario, prueba de plantillas, validación de procedimientos) a la líder de calidad desde el inicio.
8. **Blindar el uso de Logseq + Git y las convenciones faltantes:**
   - Añadir `logseq/bak/`, `logseq/.recycle/` y archivos volátiles al `.gitignore` (Etapa 1), y documentar en `instalacion.md` no usar Logseq DB ni renombrar páginas desde el título en la UI.
   - Definir en `PROPUESTA.md` § 5 el formato de identificadores de **registros de rutina** de Calidad, el significado de la letra de bloque en entregables (`INV-01-B1`), el manejo de versiones obsoletas y el acceso de Gerencia.
   - Mantener una copia maestra de los procedimientos fuera de ClickUp Docs (por ejemplo en Drive en solo lectura), ya que ClickUp Free Forever no permite proteger Docs contra edición accidental.

### Prioridad 3 — Puede esperar para después del piloto (Fase 6)

9. **Extensión del hub a proyectos, entregables y escaneo automático de `Tabla de documentos` (F3-3, F3-4):**
   - Arrancar el piloto **solo con el hub de ensayos (F3-1 y F3-2)** —o incluso empezar el piloto con los procedimientos manuales refinados— para validar primero la adopción del equipo antes de invertir horas del DT en automatizaciones secundarias.
10. **Sincronización automática CSV de `Tabla de documentos`, validadores genéricos y optimización de Linux (`rclone`):**
    - Dejarlos para la revisión de Fase 6 (F6-2), una vez que existan archivos reales y se conozca el volumen real de almacenamiento (para decidir en F6-5 si los 15 GB gratuitos de Google y el plan gratuito de ClickUp alcanzan).
11. **Ajustar los criterios de éxito (§ 20):**
    - Precisar el criterio 8 ("costo adicional = 0"), definir una prueba objetiva para el criterio 2 y agregar un criterio explícito de independencia del equipo respecto al repo del DT.
