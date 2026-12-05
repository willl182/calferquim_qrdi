# Evaluación de la propuesta QRDI (v2, 2026-12-04)

Evaluador: Fable 5.2. Fecha: 2026-12-04. Documentos leídos completos: `PROPUESTA.md` e `INSTRUCCIONES_AGENTE.md`. No leí otras evaluaciones.

## 1. Veredicto

La propuesta es sólida en lo conceptual y mejor que la mayoría de diseños de este tipo: define el sistema por sus procedimientos manuales, limita el hub a lo mecánico y nombra con honestidad el riesgo de depender del director técnico (DT). Pero no cumple todavía su propio principio rector. Lo que el equipo usa sí puede vivir sin programación; lo que hace que el proyecto piloto avance (ficha completa, literatura, protocolo, validación, reportes, respaldo, mantenimiento del hub) vive en la capa del DT, y 27 de las 40 tareas del plan son solo suyas. Además hay tres defectos técnicos que rompen el hub o el "solo lectura" tal como están escritos: los registros se generan como `.xlsx` pero el hub debe escribir en ellos desde Apps Script; los archivos que sube el equipo no quedan a nombre de la cuenta del área; y congelar una carpeta en Drive no funciona como el texto supone. Ninguno es fatal, y todos se arreglan antes de empezar con decisiones de una línea. El plazo de diez semanas no es creíble porque ata el éxito del sistema al cierre de un proyecto de investigación completo. Recomiendo seguir adelante, con los cambios de la sección 5.1 hechos antes de la Fase 1.

## 2. Fortalezas

- **Procedimiento primero, automatización después** (§9). El hub ejecuta un procedimiento escrito y el criterio 7 de §20 obliga a probarlo apagado. Es la decisión correcta y poco común.
- **El hub no decide nada** (§8, "Qué no hace"). Separa lo mecánico de lo que requiere criterio.
- **Consulta periódica en vez de webhook** (§8). Más simple, sin dirección pública, y los números dan: verifiqué 100 solicitudes por minuto en el plan gratuito.
- **Diseño ajustado a los límites reales del plan gratuito** (§7): sin adjuntos, sin campos personalizados, agentes que agrupan llamadas. Los límites que pude comprobar están bien citados.
- **Disciplina de datos independiente de la herramienta** (§12): original intocable, criterios de aceptación antes del ensayo, exclusiones anotadas, trazabilidad a ensayo y versión de protocolo.
- **"El número lo produce el script, no el modelo"** y notas de literatura con origen y verificación (§14). Son controles reales contra el fallo típico de los agentes.
- **Granularidad de ClickUp bien acotada** (§7): una tarea por proyecto, entregable, ensayo o gestión.
- **`INSTRUCCIONES_AGENTE.md` está por encima del promedio**: nombra el malentendido más probable (su §2), delimita lo que no entra (§6), obliga a pedir confirmación y a no inventar, y exige consultar la documentación oficial antes de escribir el hub.

## 3. Problemas, por gravedad

### Críticos (corregir antes de empezar)

**C1. Los registros son `.xlsx`, pero el hub tiene que escribir en ellos.**
Origen: PROPUESTA §2 y §4 ("Excel" como formato del equipo), §8 paso 5; INSTRUCCIONES Etapa 5 (`Registro_de_ensayos.xlsx`, `Tabla_de_documentos.xlsx`) frente a Etapa 6 ("agrega la fila en el registro de ensayos").
Por qué importa: el servicio de hojas de cálculo de Apps Script abre hojas nativas de Google, no archivos de Office guardados en Drive; las fuentes que encontré coinciden en que hay que convertir el archivo primero. Tal como está, el paso central del hub falla el primer día, y el agente no puede detectarlo porque no puede probar. Hay que decidir explícitamente: los registros que toca el hub (registro de ensayos, tabla de documentos, inventario si habrá recordatorios) son Hojas de Google; el Excel queda para el trabajo de análisis. Eso contradice ligeramente "formatos de oficina conocidos" (§18), y es mejor decirlo que descubrirlo en F3-1.

**C2. La cuenta del área no es dueña de lo que sube el equipo.**
Origen: §6 ("Una cuenta de Google del área... es dueña de la carpeta raíz"), §16, §18 (riesgo "Archivos de Drive a nombre de cuentas personales").
Por qué importa: en una carpeta compartida de Mi unidad, el dueño de cada archivo es quien lo crea o lo sube, y ocupa su cuota, no la del dueño de la carpeta. Los datos crudos y las fotos (lo más valioso y lo más pesado) quedarán a nombre de las cuentas de los analistas. Si un analista se va o borra su cuenta, esos archivos se van con él. La mitigación de §18 no mitiga el riesgo que nombra. Además: una cuenta gratuita tiene cuota limitada y las fotos la consumen; no se dice qué cuentas usa el equipo (personales o corporativas), ni quién conoce la contraseña y el segundo factor de la cuenta del área. Las unidades compartidas resuelven la propiedad, pero requieren Google Workspace, lo que choca con el criterio 8 de §20.

**C3. "Carpeta en solo lectura" no está definido y probablemente no es alcanzable como se describe.**
Origen: §6 (reglas), §8 ("pasar `datos_crudos/` a solo lectura"), §9 (procedimiento "Congelar los datos crudos"), §12, F4-8 (lo hace la líder de calidad).
Por qué importa: es el control de integridad central de un área de Calidad. Verifiqué que el acceso heredado de la carpeta padre no se puede quitar de una subcarpeta salvo activando "acceso limitado", y que el bloqueo de contenido de Drive se documenta para archivos; cualquier editor puede quitarlo salvo que lo ponga el dueño con restricción de dueño, y por C2 el dueño es el analista que subió el archivo. La propuesta no dice cuál mecanismo se usa, ni cómo lo ejecuta a mano la líder de calidad (prueba 2 de §2), ni si el hub puede aplicarlo sobre archivos ajenos. Sin definir esto, "datos congelados" es una convención, no un control. Alternativa barata y verificable: al congelar, el hub (o una persona) registra nombre, tamaño, fecha y suma de verificación de cada archivo en el registro del ensayo; la detección de cambios sustituye a la prevención.

**C4. El diseño no pasa la prueba 1 de su principio rector.**
Origen: §2 (prueba 1), §2 tabla ("Ficha completa en Logseq"), §11 etapas 2 a 5, §14, §16.
Por qué importa: si el DT o su PC desaparecen, el equipo conserva carpetas y tareas, pero pierde la ficha completa (el equipo solo tiene un "espejo" cuyo contenido nunca se define), las notas de literatura verificadas en que se apoya el protocolo, la biblioteca de Zotero, los borradores, los scripts de validación, la capacidad de generar reportes y a la única persona que puede arreglar el hub. La regla "el repo nunca es la única copia" (§14) contradice "ficha completa en Logseq". Las etapas 2 a 5 del flujo son todas del DT: el sistema organiza al equipo, pero el conocimiento sigue en una persona. Falta definir qué campos tiene el espejo (propongo: todos menos la bitácora privada) y publicar en `Fuentes/` o `Desarrollo/` una exportación de las notas verificadas junto con cada protocolo.

**C5. Vacío de gobierno de la información.**
Origen: §4, §15 (dos PC personales con repo y agentes), §16, F0-4, F0-5.
Por qué importa: la propuesta pone información de la empresa en una cuenta de Google que no es corporativa, en ClickUp gratuito, en dos PC personales y en tres proveedores de agentes de IA que "leen todo el proyecto" (§6). No menciona autorización de gerencia ni de sistemas, ni por qué no se usa como base el OneDrive o SharePoint que la empresa ya tiene (§4 lo deja como respaldo) y que maneja Office de forma nativa. Tampoco menciona el sistema de gestión de calidad existente ni su control de documentos, con el que la tabla de documentos y el versionado de protocolos se van a cruzar. F0-4 lo reduce a "reglas en `AGENTS.md`", que solo obligan a los agentes. Debe ser una decisión de Fase 0 con gerencia, no una nota del DT.

### Altos

**A1. El plazo de diez semanas no es realista y mezcla dos cosas.**
Origen: §17, §20.
Diez semanas con dos de holgura dejan ocho para: construir repo y tres PC, sistema base, hub en cuatro incrementos, y un proyecto de investigación completo (literatura, protocolo aprobado, ensayos, análisis, informe, cierre, lecciones), más abrir un segundo proyecto (F6-4). Empieza en diciembre. F1-5 exige por sí sola una semana, y el seguimiento es quincenal, así que en el piloto caben tres o cuatro sesiones. El éxito del sistema queda atado a que la ciencia de INV-01 termine a tiempo. Separar: el piloto del sistema termina en un hito intermedio (protocolo v1.0, tres ensayos registrados, un ciclo de reporte); el cierre de INV-01 tiene su propio calendario.

**A2. Carga sobre el DT.**
Origen: §17 (conteo propio: 27 de 40 tareas solo del DT, 6 compartidas, 7 sin él), §13, §16.
Además de implementar, el DT queda con trabajo recurrente permanente: copia mensual al archivo institucional, reporte mensual, traer la tabla de documentos en cada sesión, publicar a Drive, revisar todo lo que hacen los agentes, mantener el hub y tres PC. No hay estimación de horas por semana ni suplente para nada de esto. El riesgo "depende del DT" (§18) se mitiga para el estado, no para la operación.

**A3. El hub, tal como se especifica, tiene tres defectos de diseño.**
Origen: §8; INSTRUCCIONES Etapa 6.
- *Comentarios repetidos.* Si el nombre no cumple, el hub "deja un comentario... y no hace nada más" (Etapa 6, punto 4). Sin marca, repetirá el comentario en cada ciclo: 144 al día. Hace falta una etiqueta "por-corregir" que el hub ponga y revise.
- *Idempotencia sin mecanismo.* "Debe ser seguro ejecutarlo dos veces" no dice cómo. Si falla entre copiar la carpeta y poner la etiqueta, la siguiente pasada crea otra carpeta con otro consecutivo. Falta una clave: guardar el identificador de la tarea de ClickUp en la fila del registro y buscarla antes de crear.
- *Fallo silencioso.* El correo al DT (F3-2) cubre errores que el código atrapa. Si el disparador se desactiva, caduca la autorización o se agota la cuota, no hay código que avise; el aviso de Google llega a la cuenta del área, que nadie lee. Falta un latido: una celda "última ejecución correcta" visible para el equipo, o un correo semanal de "sigo vivo".
- Además, verifiqué que la consulta de tareas filtra por etiqueta pero no documenta exclusión, y pagina de a 100 sin incluir cerradas: "tareas sin la etiqueta estructurado" obliga a traer todo y filtrar en el script. Viable, pero el agente debe saberlo.

**A4. Hub y procedimiento manual no producen lo mismo.**
Origen: §8 pasos 3 a 6 frente a §9 "abrir un ensayo a mano"; INSTRUCCIONES Etapa 6.
El hub de §8 agrega fila en el registro de ensayos **y** en la tabla de documentos; el procedimiento manual y la Etapa 6 solo en el registro. El manual toma el consecutivo del registro; la Etapa 6, de las carpetas existentes: pueden divergir. El manual no pone la etiqueta "estructurado", así que al volver a encender el hub procesará de nuevo los ensayos abiertos a mano (justo el escenario del criterio 7). La Etapa 6 exige "resultado idéntico" y deja al agente decidir cuál corregir; debe decidirlo la propuesta.

**A5. Proyectos y entregables no están especificados para el hub.**
Origen: §5, §8 ("abrir proyectos y entregables con la misma lógica"), F3-3.
La "misma lógica" no aplica. Un proyecto nuevo no tiene código todavía (¿lo asigna el hub a partir de la etiqueta de línea?). Un entregable lleva "letra del bloque y número" (INV-01-B1) y nunca se define qué es un bloque ni quién elige la letra. El hub tampoco puede saber si un entregable es protocolo o informe para elegir la carpeta modelo. F3-3 no es construible sin estas reglas.

**A6. Criterios de éxito incompletos o engañosos.**
Origen: §20.
- El criterio 8 ("costo en licencias cero") omite las suscripciones de los agentes, Elicit y Litmaps, que alguien paga; si las paga el DT, es otra forma de dependencia de una persona.
- Ningún criterio mide la prueba 1 de §2 (ausencia del DT). F6-4 se acerca, pero está fuera de los criterios.
- El criterio 2 ("menos de un minuto") no dice quién busca, qué documento ni cuántas veces.
- No hay criterio de carga (horas del DT y del equipo) ni de continuidad del uso tras el piloto.
- El criterio 5 depende de un script que se escribe tarde y que solo entiende el DT.

### Medios

**M1. La tabla de documentos tiene tres escritores y ninguna sincronización.** §2 dice que manda la hoja de Drive; la llenan el equipo, el hub (F3-4) y los agentes; el DT trae una copia CSV "en cada sesión" (§2) o "al cerrar" (INSTRUCCIONES Etapa 1, `AGENTS.md` punto 6), y la sincronización automática está fuera de alcance (INSTRUCCIONES §6). En Linux sin rclone no hay forma definida de traerla. El llenado "recorriendo las carpetas" (F3-4) no puede asignar identificador, tipo, etapa ni versión; solo detectar archivos nuevos.

**M2. Presupuesto de ejecución del hub.** Verifiqué que una cuenta gratuita tiene 90 minutos diarios de disparadores y 6 minutos por ejecución. Cada 5 minutos son 288 ejecuciones (unos 19 segundos de promedio disponible); cada 10, 144 (unos 37). Para ensayos alcanza; el recorrido de carpetas de F3-4 puede agotarlo. Fijar 10 minutos (como ya hace la Etapa 6) y correr F3-4 una vez al día.

**M3. Carga de reportes desproporcionada para cuatro personas.** §10 y §13: reunión quincenal con agenda anotada, reporte quincenal por entregable, mensual por línea y mensual del área, más la bitácora en comentarios de ClickUp. Es la misma información en cuatro lugares. Además §13 dice "dos páginas como máximo" y enseguida aplica 1:3:25 para gerencia. Propuesta: el reporte quincenal *es* la agenda anotada con semáforo; reporte escrito solo el mensual.

**M4. `Gerencia/` dentro de `QRDI/`.** §6 la marca "privada" bajo una raíz que todo el equipo edita. Solo funciona con "acceso limitado" en la subcarpeta; es más simple y seguro sacarla de la raíz. Tampoco se dice privada respecto de quién.

**M5. Las reglas para agentes no están impuestas por nada.** §6 dice que los agentes escriben solo en cuatro carpetas, pero con Drive para escritorio tienen acceso de escritura a todo el árbol. Es una convención en `AGENTS.md`. La mitigación de §18 ("datos crudos en solo lectura") depende de C3.

**M6. Logseq sobre la raíz del repo.** INSTRUCCIONES §4 y Etapa 1. Logseq indexa todo Markdown bajo la raíz: `docs/`, `plantillas/`, `proyectos/` y `README.md` aparecerán como páginas, y las plantillas como páginas reales. Se evita con la lista de ocultos en `logseq/config.edn`, que las instrucciones prohíben crear. Falta además ignorar en git `logseq/bak/` y `logseq/.recycle/`. Sobre `title::` distinto del nombre de archivo: los foros indican que el título manda sobre el nombre y que Logseq puede renombrar el archivo al editar el título; eso rompería la regla de nombres y los enlaces `[[INV-01]]`. Hay que probarlo en F1-3 antes de crear páginas en serie.

**M7. El respaldo de ClickUp no es un respaldo.** §16: "Reportes guardados en `Seguimiento/`" no recupera tareas, estados ni los comentarios que §7 declara bitácora. Falta una exportación periódica (puede hacerla el propio hub a una hoja).

**M8. Fotos.** §5 exige `ensayo_fecha_consecutivo`; §6 dice que se suben desde el celular, que las nombra a su manera. Nadie las renombra. O lo hace el hub al congelar, o se retira la regla.

**M9. Estados y aprobación.** La líder "aprueba datos y registros" (§3), pero la lista Ensayos no tiene estado de aprobación (§7); "Datos cargados" dispara el congelado sin revisión previa.

**M10. Cabos sueltos menores.** Identificador de registros de rutina prometido y no definido (§5). Recordatorios a 6 y 12 meses sin lugar donde vivan (§10). §8 dice "5 a 10 minutos" y la Etapa 6 dice 10. §2 dice "tres minutos"; INSTRUCCIONES Etapa 2, "menos de cinco". Catorce herramientas (§4) para un área de cuatro, tres de ellas arneses de agentes distintos.

### Sobre `INSTRUCCIONES_AGENTE.md`

**I1. Desfase con el estado real del repo.** La Etapa 1 ordena `git init -b main`, pero el repo ya existe, en la rama `master`, con un commit que crea `.gitattributes`. El agente debe saber si renombra la rama y si revisa o reescribe ese archivo.

**I2. Criterios de terminado no verificables por el agente.**
- Etapa 5: "cada uno abre correctamente". El agente no tiene Office; a lo sumo puede reabrir con la misma librería. Decirlo así.
- Etapa 6: "el README permite desplegarlo y probarlo sin más ayuda". Solo lo verifica el DT.
- Etapa 2: "cada documento debe poder leerse solo" y "en menos de cinco minutos" son juicios, no comprobaciones.
- Etapa 4: "no hay ningún dato inventado" no es comprobable; mejor "todo campo sin fuente en la propuesta queda vacío y listado en `pendientes.md`".

**I3. Orden.** La Etapa 6 escribe el hub antes de que nadie haya probado el procedimiento manual (F2-6), contra §9 de la propuesta ("se escriben primero y se automatizan después"). Un borrador sin probar que luego hay que alinear es trabajo doble. Mejor sacar la Etapa 6 de este encargo y hacerla después de F2-6. A nivel de plan, la Fase 1 (capa del DT) va antes que la Fase 2 (sistema base): se construye primero la cara opcional. Pueden ir en paralelo, y F1-5 no debería bloquear nada.

**I4. Ambigüedades.**
- `recursos/` y `gestion/informes/` aparecen en la estructura (Etapa 1) sin propósito y no existen en §14 de la propuesta.
- Las carpetas vacías no se versionan; solo la Etapa 4 menciona `.gitkeep`. `journals/`, `pages/`, `hub/` y otras desaparecerán del remoto.
- La carpeta modelo `proyecto/` de la Etapa 5 solo trae `Ensayos/`; faltan `Fuentes/`, `Desarrollo/`, `Analisis/`, `Entregables/`, `Seguimiento/`, `Administrativo/`, `Cierre/` de §6. Las carpetas vacías `datos_crudos/` y `fotos/` pueden perderse al subir por web (no verificado).
- Fuente de verdad de las plantillas de oficina: se generan por script y quedan fuera de git; en F6-3 se ajustarán en Drive. Tras la primera subida, ¿manda Drive o el script? Para cumplir §2 debería mandar Drive, y el script ser descartable.
- La Etapa 2 pide "no copies y pegues" y a la vez mantener `PROPUESTA.md` en `docs/`: quedan dos fuentes que pueden divergir. Indicar cuál manda.
- El verificador marca "archivos de extensiones prohibidas" sin lista; y `salida_plantillas/` contiene justo esas extensiones, así que debe excluir lo ignorado por git.
- `CLAUDE.md` con `@AGENTS.md` y la advertencia sobre `GEMINI.md`: ver sección 4; la precedencia no está en la documentación oficial.
- El primer resumen al DT, la confirmación antes de `push` y "pregunta solo si te bloquea" conviven bien; pero no se dice qué hacer si el DT no responde las tres preguntas de la Etapa 0 (por ejemplo, F0-1 sigue pendiente en §19).

## 4. Supuestos verificados y no verificados

Verificado hoy contra la fuente indicada. "Fuente secundaria" significa que no es documentación oficial del proveedor.

| Supuesto | Estado | Fuente y nota |
|---|---|---|
| API de ClickUp: 100 solicitudes por minuto por token en el plan gratuito (§7) | Verificado | developer.clickup.com, límites de tasa |
| MCP de ClickUp: 100 llamadas diarias por persona en el plan gratuito (§7) | Verificado | developer.clickup.com; ventana móvil de 24 horas, disponible en todos los planes |
| ClickUp gratuito: 60 MB de almacenamiento (§7) | Verificado | help.clickup.com, límites de almacenamiento (leído vía resultado de búsqueda) |
| Invitados con edición completa en el plan gratuito (§7) | Fuente secundaria | Coinciden varias páginas de terceros; no leí la página oficial |
| Usos limitados de campos personalizados que no se renuevan (§7) | No verificado | La página oficial devolvió error 403; terceros dan cifras distintas |
| Las relaciones cuentan como campos personalizados (§7) | No verificado | Sin fuente |
| Consulta de tareas: filtra por etiqueta, no documenta exclusión, 100 por página, cerradas excluidas por defecto | Verificado | developer.clickup.com, referencia de Get Tasks |
| Etiquetas, estados propios por lista y documentos disponibles en el plan gratuito (§7) | No verificado | Lo doy por probable, de memoria |
| Apps Script, cuenta gratuita: 90 min diarios de disparadores, 6 min por ejecución, 20 000 solicitudes externas y 100 destinatarios de correo al día (§8) | Verificado | developers.google.com, cuotas de Apps Script |
| Disparador de tiempo cada 5 o 10 minutos (§8) | No verificado hoy | De memoria, los intervalos permitidos son 1, 5, 10, 15 y 30 minutos |
| Apps Script no escribe filas en un `.xlsx` sin convertirlo (C1) | Fuente secundaria | Foros y ejemplos coinciden; no encontré una frase oficial. Probar antes de F3-1 |
| En carpetas compartidas de Mi unidad, el archivo es de quien lo sube y ocupa su cuota (C2) | Verificado en parte | Ayuda de Google ("eres dueño de lo que creas o subes") y guías universitarias |
| El acceso heredado no se quita de una subcarpeta salvo con "acceso limitado" (C3, M4) | Verificado | developers.google.com, carpetas con acceso limitado |
| Bloqueo de contenido: lo quita cualquier editor salvo restricción de dueño; documentado para archivos (C3) | Verificado | developers.google.com, protección de contenido. No aclara el efecto sobre carpetas |
| Google no publica Drive para escritorio en Linux (§15) | No verificado hoy | De memoria, cierto |
| `title::` de Logseq prevalece sobre el nombre de archivo y puede provocar renombrado (M6) | Fuente secundaria | Foro de Logseq, mensajes de fechas variadas. Probar en F1-3 |
| Logseq indexa todo el Markdown de la raíz del grafo (M6) | No verificado | De memoria |
| `GEMINI.md` tiene prioridad sobre `AGENTS.md` en Antigravity (INSTRUCCIONES Etapa 1) | No confirmado | La documentación oficial lista ambos archivos sin fijar precedencia; solo blogs la afirman. No crear `GEMINI.md` sigue siendo prudente |
| Sintaxis `@AGENTS.md` en `CLAUDE.md` | No verificado | De memoria, correcta |
| Cuota de almacenamiento de la cuenta gratuita de Google | No verificado | No la consulté |
| Qué cuentas y licencias tiene hoy la empresa (Microsoft 365, Google) | No verificable | Depende de la empresa; condiciona C2 y C5 |

## 5. Recomendaciones priorizadas

### 5.1 Antes de empezar (bloquean la Fase 1)

1. **Decidir el formato de los registros que toca el hub** (C1): Hojas de Google para registro de ensayos, tabla de documentos e inventario. Ajustar §2, §9 y la Etapa 5 (el script genera `.xlsx` solo como semilla para convertir, o esas hojas se crean a mano en `_PLANTILLAS/`).
2. **Resolver propiedad y congelado en Drive con una prueba de una hora** (C2, C3): con la cuenta del área y una cuenta de analista, subir un archivo, intentar bloquearlo y transferirlo. Con el resultado, elegir entre unidad compartida de pago, transferencia de propiedad al congelar, o registro de sumas de verificación. Escribir el mecanismo en el procedimiento "Congelar los datos crudos".
3. **Llevar a gerencia y a sistemas la decisión de dónde vive la información** (C5): cuenta de Google no corporativa, PC personales y agentes con lectura sobre el proyecto. Preguntar explícitamente por qué no SharePoint como base. Añadirlo como F0-7, con responsable distinto del DT para la aprobación.
4. **Definir el espejo de la ficha y publicar las notas verificadas** (C4): el espejo lleva todos los campos de la ficha salvo la bitácora; cada protocolo publicado va acompañado en Drive de las notas de literatura que lo sustentan.
5. **Alinear hub y procedimiento manual en la propuesta, no en el agente** (A4, A3): mismos pasos, misma fuente del consecutivo, etiqueta "estructurado" también a mano, identificador de la tarea en la fila del registro, etiqueta "por-corregir", latido visible.
6. **Corregir `INSTRUCCIONES_AGENTE.md`** (I1 a I4): estado real del repo y rama; sacar la Etapa 6 hasta después de F2-6; completar la carpeta modelo de proyecto; `.gitkeep`; reescribir los cuatro criterios no verificables; declarar que tras la primera subida las plantillas mandan en Drive.
7. **Separar el piloto del sistema del cierre de INV-01** (A1): criterios de §20 medidos en un hito intermedio; cronograma propio para la investigación.

### 5.2 Durante el piloto

8. Poner el sistema base (Fase 2) en paralelo con el repo (Fase 1), y F2-6 lo antes posible: es la prueba que más información da.
9. Probar Logseq con una página antes de crear plantillas en serie (M6): comportamiento de `title::`, ocultar `docs/` y `plantillas/`, ignorar `logseq/bak/`.
10. Fundir reporte quincenal y agenda anotada (M3). Resolver la contradicción entre dos páginas y 1:3:25.
11. Medir las horas semanales del DT dedicadas al sistema y nombrar un suplente para dos tareas: copia mensual y reinicio del hub (A2).
12. Especificar proyectos y entregables (qué es un bloque, quién asigna el código) antes de F3-3 (A5).
13. Sacar `Gerencia/` de la raíz (M4). Añadir exportación periódica de ClickUp (M7).

### 5.3 Puede esperar

14. F3-4 (llenado automático de la tabla de documentos) y recordatorios de equipos: valor bajo frente a su costo y riesgo de cuota. Decidir tras F6-2.
15. Reducir herramientas de la capa del DT a las que realmente se usen al cabo del piloto (M10).
16. Renombrado de fotos, identificador de registros de rutina, recordatorios a 6 y 12 meses (M8, M10).
17. Añadir a §20 un criterio de ausencia del DT (dos semanas sin él, el equipo abre, registra y reporta) y uno de costo total real (A6).
