# Sistema de gestión QRDI: propuesta

Versión 2, del 2026-12-04. Reemplaza la versión anterior.

Este documento describe qué es el sistema y por qué está diseñado así. El archivo `INSTRUCCIONES_AGENTE.md` describe cómo construir el repositorio a partir de él.

## 1. Resumen

El área de Calidad, Investigación y Desarrollo (QRDI) necesita dar estructura a su trabajo: carpetas, entregas, responsables y seguimiento. El sistema tiene tres partes:

- **Sistema base.** Google Drive y ClickUp, con archivos de Excel, Word y PowerPoint, plantillas y procedimientos escritos. Es lo que usa el equipo y funciona sin que nadie programe.
- **Hub.** Un script en Google que arma carpetas y registros cuando alguien abre un proyecto, un ensayo o un entregable en ClickUp. Automatiza los procedimientos; no los reemplaza.
- **Capa del director técnico.** Un repositorio git con Logseq y agentes de IA, desde donde el director técnico (DT) piensa, redacta, valida y administra.

Se prueba con un proyecto piloto: INV-01 Isotermas en suelo.

## 2. Principio rector

**El sistema debe poder funcionar sin programación. El DT lo opera con programación porque así trabaja.**

De ahí salen dos pruebas que todo cambio debe pasar:

1. Si llega otro director que no programa, o el PC del DT desaparece, el equipo sigue trabajando igual.
2. Si el hub deja de funcionar, cualquiera hace a mano en tres minutos lo que el hub hacía.

### Las dos caras

Cada pieza tiene una versión para el equipo y otra para el DT.

| Pieza | Cara del equipo | Cara del DT |
|---|---|---|
| Centro | Drive y ClickUp | Logseq y el repositorio |
| Ficha de proyecto | Espejo en Drive y en ClickUp | Ficha completa en Logseq |
| Tabla de documentos | Hoja de cálculo en Drive; es la que manda | Copia CSV en el repo, traída en cada sesión |
| Protocolos e informes | Cargan insumos en Word o Excel y reciben la versión final | Redacta y sistematiza en el repo; publica la versión final en Drive |
| Análisis hecho por el equipo | Excel | Script que valida ese Excel |
| Análisis hecho por el DT | Excel que pueden leer | Script y Excel, los dos |
| Seguimiento | ClickUp, directamente | ClickUp, a mano o con agente |
| Reportes | Los redactan con plantilla, para el DT y para gerencia | Los genera con agente sobre la misma plantilla y los revisa |

## 3. Personas

| Persona | Papel |
|---|---|
| Director técnico (DT) | Dirige el área, administra el sistema, reporta a gerencia |
| Líder de calidad | Lidera la línea de Calidad; aprueba datos y registros |
| Analistas (2) | Ejecutan ensayos y desarrollos; lideran entregables |
| Gerencia | Recibe reportes y toma decisiones |

Los cuatro integrantes del área usan ClickUp y Drive, incluido el DT. Cada uno, o todos a la vez, lleva líneas propias o compartidas.

## 4. Herramientas

| Herramienta | Parte | Para qué |
|---|---|---|
| Google Drive | Base | Archivos, plantillas, registros, entregables |
| ClickUp, plan gratuito | Base | Proyectos, entregables, ensayos, gestiones y su estado |
| Excel, Word, PowerPoint | Base | Formato de trabajo del equipo |
| Google Apps Script | Hub | Automatizar la creación de estructura |
| Logseq sobre un repositorio git | Capa DT | Diario, fichas completas, notas, borradores |
| GitHub, repositorio privado | Capa DT | Historial, respaldo, sincronización entre PC |
| T3 Code con Claude Code, Codex y Antigravity | Capa DT | Agentes que redactan, validan y publican |
| Elicit, Litmaps | Capa DT | Búsqueda de literatura |
| Zotero | Capa DT | Referencias, con enlace al PDF en Drive |
| Gemini Notebook | Capa DT | Trabajo de las fuentes con cita |
| OneDrive o SharePoint de la empresa | Respaldo | Archivo institucional |

## 5. Convenciones

| Elemento | Formato | Ejemplo |
|---|---|---|
| Línea | Tres letras | CAL, INV, DES |
| Proyecto | Línea y consecutivo de dos cifras | INV-01 |
| Entregable | Proyecto, letra del bloque y número | INV-01-B1 |
| Documento | Proyecto, D y tres cifras | INV-01-D012 |
| Ensayo | Proyecto, E y dos cifras | INV-01-E03 |
| Reactivo, material, equipo | Prefijo y tres cifras | REA-001, MAT-001, EQP-001 |
| Versión | v mayor.menor | v1.0, v1.1 |
| Fecha | Año-mes-día | 2026-12-04 |
| PDF de literatura | autor_año_palabra-clave | `giles_1974_clasificacion.pdf` |
| Foto | ensayo_fecha_consecutivo | `INV-01-E03_2026-12-04_01.jpg` |

Nombres de archivo y carpeta: sin tildes, eñes ni espacios; palabras separadas por guion o guion bajo; sin los caracteres que Windows prohíbe; sin nombres que solo difieran en mayúsculas.

Calidad tiene dos tipos de trabajo: **proyectos**, con inicio y cierre, y **registros de rutina**, que son operación continua. Los de rutina no llevan ficha de proyecto, pero sí identificador para poder citarlos.

## 6. Estructura de Drive

Una cuenta de Google del área, no de una persona, es dueña de la carpeta raíz.

```
QRDI/
├── _PLANTILLAS/            carpetas modelo: proyecto, ensayo, entregable
├── Recursos/
│   ├── Inventario          hoja: reactivos, materiales, equipos
│   ├── Fichas_de_seguridad/
│   ├── Certificados/
│   └── Manuales_de_equipos/
├── CAL/
│   ├── Registros_de_rutina/    por año
│   └── CAL-01_.../
├── INV/
│   └── INV-01_isotermas/
│       ├── Ficha_del_proyecto      espejo de la ficha
│       ├── Tabla_de_documentos     hoja de cálculo
│       ├── Fuentes/                PDF y exportaciones de búsquedas
│       ├── Desarrollo/             trabajo en curso
│       ├── Ensayos/
│       │   ├── Registro_de_ensayos hoja de cálculo
│       │   └── INV-01-E03/
│       │       ├── datos_crudos/
│       │       └── fotos/
│       ├── Analisis/
│       ├── Entregables/            versiones vigentes
│       ├── Seguimiento/            agendas anotadas y reportes
│       ├── Administrativo/         cotizaciones y soportes
│       └── Cierre/                 copias finales al terminar
├── DES/
└── Gerencia/               privada
```

Reglas:

- Los datos crudos y las fotos no se editan. Se trabaja sobre una copia.
- Al terminar la captura de un ensayo, su carpeta `datos_crudos/` pasa a solo lectura.
- La carpeta `Fuentes/` se comparte solo con el equipo, nunca por enlace público.
- Las fotos se suben desde el celular con la app de Drive, directo a la carpeta del ensayo.
- Los agentes del DT leen todo el proyecto y solo escriben en `Analisis/`, `Entregables/`, `Seguimiento/` y `Gerencia/`.

## 7. ClickUp

Un espacio "QRDI" con cuatro listas y un documento de entrada. La línea se marca con etiqueta (CAL, INV, DES).

| Lista | Una tarea es | Estados |
|---|---|---|
| Proyectos | Un proyecto; su descripción es el espejo de la ficha | Idea, Diseño, Ejecución, Análisis, Cierre, Cerrado |
| Entregables | Un producto concreto del proyecto, con un solo líder | Pendiente, En curso, En revisión, Aprobado |
| Ensayos | Un ensayo de laboratorio | Planeado, En curso, Datos cargados, Analizado |
| Gestiones | Una cotización, compra, correo o trámite | Pendiente, En trámite, Hecho |

El documento "Inicio" explica cómo se usa el espacio y contiene los procedimientos manuales.

Reglas de uso:

- Nivel de detalle: una tarea por proyecto, entregable, ensayo o gestión. Nunca microtareas diarias.
- Cada entregable tiene un solo responsable asignado.
- El semáforo del entregable se marca con etiqueta: verde, amarillo o rojo.
- Los comentarios de la tarea son la bitácora de avance.
- El DT registra sus propios avances igual que los demás.

Límites del plan gratuito que condicionan el diseño:

| Límite | Consecuencia |
|---|---|
| 60 MB de almacenamiento | No se adjuntan archivos; solo enlaces de Drive |
| Usos limitados de campos personalizados, que no se renuevan | No se usan campos personalizados |
| Las relaciones entre tareas cuentan como campos personalizados | Las tareas se vinculan pegando el enlace |
| Todo invitado puede editar | Solo entra gente de confianza |
| 100 llamadas diarias por persona para agentes (MCP) | Los agentes actualizan al cierre de la sesión |
| 100 solicitudes por minuto a la API | Suficiente para el hub |

## 8. El hub

**Qué hace.** Cuando alguien crea una tarea en ClickUp, el hub arma la estructura correspondiente en Drive y devuelve los enlaces a la tarea.

**Ejemplo con un ensayo:**

1. Un analista crea en la lista Ensayos la tarea "INV-01 fósforo suelo A".
2. El hub la detecta en su siguiente revisión.
3. Le asigna el consecutivo y la renombra: "INV-01-E04 fósforo suelo A".
4. Copia la carpeta modelo de ensayo dentro de `Ensayos/` del proyecto.
5. Agrega la fila en el registro de ensayos y en la tabla de documentos.
6. Escribe en la tarea un comentario con los enlaces y le pone la etiqueta "estructurado".

**Cómo funciona.** Es un script de Google Apps Script que corre en la cuenta de Google del área, cada 5 a 10 minutos, y consulta la API de ClickUp. Se eligió la consulta periódica en vez del aviso inmediato porque es más simple, no expone ninguna dirección pública y funciona con seguridad en el plan gratuito.

**Reglas:**

- La lista define el tipo de elemento.
- El nombre de la tarea empieza con el código del proyecto. Si no cumple, el hub deja un comentario pidiendo corregirlo.
- La etiqueta "estructurado" evita procesar dos veces.
- Si el hub no puede procesar una tarea, envía un correo al DT.
- El token de ClickUp y los identificadores se guardan como propiedades del script, nunca en el código.

**Otras tareas del hub**, en este orden de prioridad: abrir proyectos y entregables con la misma lógica; llenar la tabla de documentos recorriendo las carpetas; pasar `datos_crudos/` a solo lectura cuando el ensayo llega a "Datos cargados"; recordatorios de verificación de equipos.

**Qué no hace.** Nada que requiera criterio: redactar, resumir, validar o decidir. Eso es del equipo o de los agentes del DT.

## 9. Plantillas y procedimientos manuales

Las plantillas y los procedimientos son la definición del sistema. El hub solo ejecuta lo que el procedimiento dice. Por eso se escriben primero y se automatizan después.

**Carpetas modelo en `_PLANTILLAS/`:**

| Modelo | Contenido |
|---|---|
| Proyecto | Subcarpetas del proyecto, ficha, tabla de documentos, registro de ensayos, página de entregables, registro de riesgos |
| Ensayo | `datos_crudos/`, `fotos/`, hoja de registro del ensayo, hoja de cálculo |
| Entregable: protocolo | Plantilla de protocolo en Word |
| Entregable: informe | Plantilla de informe en Word y en PowerPoint |

**Plantillas de gestión:** reporte de avance, agenda anotada, acta de cierre.

**Procedimientos de una página**, publicados en el documento Inicio:

- Abrir un proyecto.
- Abrir un ensayo.
- Abrir un entregable.
- Congelar los datos crudos de un ensayo.
- Publicar una versión nueva de un protocolo.
- Cerrar un proyecto.

Ejemplo, abrir un ensayo a mano:

1. Crear la tarea en la lista Ensayos, con el nombre empezando por el código del proyecto.
2. Mirar en el registro de ensayos el último consecutivo y tomar el siguiente.
3. Renombrar la tarea con el identificador completo.
4. Copiar la carpeta modelo de ensayo dentro de `Ensayos/` y nombrarla con el identificador.
5. Agregar la fila en el registro de ensayos, con el enlace a la carpeta.
6. Pegar el enlace de la carpeta en la tarea.

Con el hub, la persona hace solo el paso 1.

### Campos de los registros

**Tabla de documentos:** id, tipo, título, etapa, versión, enlace, ruta, relacionado, estado (borrador, vigente, obsoleto), responsable, fecha.

**Registro de ensayos:** id, fecha, operador, verificador, protocolo y versión, muestra, condiciones, reactivos con lote, equipos, archivo de datos crudos, estado de los datos (crudos o listos para análisis), cumple criterios de aceptación, desviaciones, carpeta de fotos, entregable al que aporta.

**Inventario:** tres hojas.

- Reactivos: id, nombre, grado o pureza, marca, lote, vencimiento, ubicación, cantidad, ficha de seguridad, certificado.
- Materiales: id, descripción, especificación, proveedor, cantidad.
- Equipos: id, nombre, modelo, última verificación, próxima verificación, manual.

## 10. Gestión de un proyecto

Tomado del enfoque de gestión ligera de proyectos de investigación de Paprica, ajustado a un equipo de cuatro.

**Al abrir:**

- **Ficha del proyecto:** pregunta o problema, objetivo, alcance, criterios de terminado, responsables, insumos de otros proyectos, restricciones, fecha de entrega.
- **Página de entregables:** una sola página con los productos del proyecto escritos como sustantivos (protocolo aprobado, datos crudos, curvas ajustadas, informe), cada uno con un líder único y un aprobador.
- **Cronograma hacia atrás:** se parte de la fecha de entrega y se calcula hacia atrás, dejando al menos dos semanas de holgura al final.
- **Registro de riesgos:** los principales riesgos con su respuesta (mitigar, evitar, transferir, aceptar) y también las oportunidades.
- **Reunión de arranque** con los cuatro: alcance, entregables, responsables y fechas.

**Durante:**

- **Seguimiento quincenal por entregable**, con semáforo:
  - Verde: avanza dentro de plazo; los problemas se resuelven internamente.
  - Amarillo: hay un riesgo que puede obligar a cambiar el plan.
  - Rojo: está detenido y necesita una decisión o ayuda externa. El rojo es una petición de ayuda, no una falta.
- **Agenda anotada:** en cada reunión se escriben, sobre la misma agenda, las decisiones y las acciones con responsable y fecha. Reemplaza al acta.
- **Control de cambios:** si cambia el alcance, se ajusta plazo, recursos u otro entregable, y queda escrito en la agenda y en la ficha.

**Al cerrar:**

- Copias finales en la carpeta `Cierre/`.
- Sesión de lecciones aprendidas, de 30 a 90 minutos.
- Copia al archivo institucional.
- Recordatorio a 6 y 12 meses para verificar si el resultado se usó.

## 11. Flujo de un proyecto

| Etapa | Quién | Qué queda | Dónde |
|---|---|---|---|
| 1. Apertura | DT o líder | Ficha, entregables, cronograma, riesgos | Drive y ClickUp; ficha completa en Logseq |
| 2. Búsqueda de literatura | DT | Consulta, fecha, filtros y exportación | Ficha y `Fuentes/` |
| 3. Fuentes | DT | PDF con nombre normalizado y referencia | `Fuentes/` y Zotero |
| 4. Trabajo de fuentes | DT | Notas con cita, origen y verificación | Logseq |
| 5. Protocolo | Equipo carga insumos; DT sistematiza | Versión oficial numerada | Borrador en repo; oficial en `Entregables/` |
| 6. Ensayos | Analistas | Registro, datos crudos, fotos | `Ensayos/` y lista Ensayos |
| 7. Análisis | Equipo en Excel, o DT con script y Excel | Tablas y gráficas | `Analisis/` |
| 8. Informe | Equipo o DT | Informe final | `Entregables/` |
| 9. Cierre | DT y equipo | Carpeta de cierre y lecciones | `Cierre/` y OneDrive |

Las gestiones (cotizaciones, compras, correos) corren en paralelo en la lista Gestiones, con soporte en `Administrativo/`.

**Encadenamiento entre líneas.** Como los identificadores son únicos entre líneas, un resultado de Calidad se cita como insumo de un proyecto de Investigación o Desarrollo en la sección de insumos de la ficha y en la columna "relacionado" de la tabla de documentos.

## 12. Datos y análisis

Principios que no dependen de programar:

- El archivo original no se edita. Se trabaja sobre una copia.
- Al terminar la captura, los datos se congelan: carpeta en solo lectura.
- Los criterios de aceptación (duplicados, blancos, recuperación) y de exclusión de datos se escriben en el protocolo antes del ensayo.
- Una exclusión de datos se anota con su razón; no se borra la fila.
- Cada resultado indica de qué ensayos y de qué versión del protocolo salió.

Reparto del análisis:

- **Lo hace el equipo:** en Excel. El DT escribe un script que lee ese archivo, recalcula y avisa si algo no coincide.
- **Lo hace el DT:** con script, y entrega además un Excel equivalente que el equipo puede leer y seguir.

## 13. Reportes

| Reporte | Quién lo hace | Para quién | Frecuencia |
|---|---|---|---|
| Avance de entregables | Cada líder de entregable | DT | Quincenal |
| Avance de línea o proyecto | Líder de calidad y analistas | DT y gerencia | Mensual o al hito |
| Reporte del área | DT | Gerencia | Mensual |

Todos usan la misma plantilla, de dos páginas como máximo:

1. Logros desde el último reporte.
2. Próximos hitos.
3. Riesgos y bloqueos.
4. Cambios de alcance, plazo o recursos.
5. Decisiones que se necesitan, con fecha límite.
6. Cronograma con una línea que marca la fecha del reporte.

Para gerencia aplica la regla 1:3:25: una página de mensajes clave, tres de resumen con evidencia, y el detalle técnico como anexo.

El DT genera su reporte con un agente siguiendo la plantilla, lo revisa y hace las correcciones gruesas también con agente.

## 14. Capa del director técnico

**Repositorio `calferquim_qrdi`**, privado, que es también el grafo de Logseq.

- `journals/` y `pages/`: diario, fichas completas, notas de literatura, página Gerencia.
- `proyectos/<proyecto>/`: borradores de protocolos e informes, copias de datos, scripts, copia CSV de la tabla de documentos.
- `plantillas/`, `docs/`, `hub/`, `scripts/`.

**Reglas:**

- Solo texto. Nada de PDF, fotos ni archivos de Office.
- El repo nunca vive dentro de una carpeta sincronizada.
- Cada sesión empieza trayendo cambios y termina subiéndolos.
- Lo que el equipo necesita se publica en Drive; el repo nunca es la única copia.

**Agentes.** Redactan, estructuran, validan, generan reportes, publican en Drive y actualizan ClickUp, siempre con revisión del DT. Ningún resultado numérico sale de una conversación con un modelo: el agente escribe el script y el script produce el número.

**Notas de literatura.** Cada una indica su origen (notebook, modelo o propia) y si fue verificada contra el PDF. Un protocolo solo se apoya en notas verificadas.

**Gestión propia.** Página "Gerencia" con compromisos y decisiones; etiqueta `#gerencia` en el diario para lo que merece reportarse.

**Prácticas recomendadas para esta capa**, opcionales: sumas de verificación de los datos crudos, comprobaciones dentro de los scripts, un solo comando que rehace el análisis, archivo de versiones de librerías, etiqueta de git al cierre.

## 15. Equipos

| PC | Papel | Qué lleva |
|---|---|---|
| Windows de trabajo, propio | Estación principal | Repo, Logseq, T3 Code y agentes, Zotero, Drive para escritorio |
| Windows de trabajo, compartido | Solo navegador | ClickUp, Drive y Gemini Notebook por web; sin repo ni credenciales |
| Linux personal (2) | Estaciones secundarias | Repo, Logseq, T3 Code y agentes; Drive por rclone o web |

Google no publica Drive para escritorio en Linux.

## 16. Seguridad y respaldo

| Información | Copia principal | Respaldo |
|---|---|---|
| Archivos del equipo | Google Drive | OneDrive o SharePoint, copia mensual y al cierre |
| Notas y borradores del DT | Repo local | GitHub privado |
| Tareas y seguimiento | ClickUp | Reportes guardados en `Seguimiento/` |

- La cuenta del área es dueña de Drive, del script del hub y del token de ClickUp.
- El PC compartido no guarda sesiones ni credenciales.
- Información sensible sobre personas: fuera del repo y fuera del alcance de los agentes.
- Las reglas de confidencialidad se escriben en `AGENTS.md`.

## 17. Plan de implementación

Las fechas se fijan hacia atrás desde la fecha de entrega del piloto, con dos semanas de holgura. Duración estimada: diez semanas.

### Fase 0. Decisiones

| ID | Tarea | Responsable | Terminado cuando |
|---|---|---|---|
| F0-1 | Definir el dueño del repo en GitHub | DT | Decisión tomada |
| F0-2 | Crear la cuenta de Google del área | DT | Cuenta creada y recuperación documentada |
| F0-3 | Definir con qué cuenta se genera el token de ClickUp | DT | Cuenta definida |
| F0-4 | Escribir las reglas de confidencialidad | DT | Incluidas en `AGENTS.md` |
| F0-5 | Decidir qué baja a los PC personales | DT | Decisión anotada |
| F0-6 | Fijar la fecha de entrega del piloto | DT | Cronograma hacia atrás con holgura |

### Fase 1. Repositorio

| ID | Tarea | Responsable | Terminado cuando |
|---|---|---|---|
| F1-1 | Construir el repo según `INSTRUCCIONES_AGENTE.md` | DT con agente | Todas las etapas cumplen su criterio |
| F1-2 | Subir a GitHub como privado | DT con agente | Repo remoto verificado como privado |
| F1-3 | Abrir el repo como grafo de Logseq | DT | Una página creada se ve tras sincronizar |
| F1-4 | Clonar e instalar en los otros dos PC | DT | Cada PC ejecuta una tarea de prueba |
| F1-5 | Probar la rutina de sesión | DT | Una semana sin conflictos de fusión |

### Fase 2. Sistema base

| ID | Tarea | Responsable | Terminado cuando |
|---|---|---|---|
| F2-1 | Crear el árbol de Drive y sus permisos | DT | Cada integrante entra a lo que le corresponde |
| F2-2 | Subir las carpetas modelo a `_PLANTILLAS/` | DT | Modelos de proyecto, ensayo y entregable disponibles |
| F2-3 | Crear el espacio, las listas y las etiquetas en ClickUp | DT | Estructura creada sin campos personalizados |
| F2-4 | Publicar el documento Inicio con los procedimientos | DT | La líder de calidad lo sigue sin ayuda |
| F2-5 | Cargar el inventario | Líder y analistas | Reactivos y equipos del piloto registrados |
| F2-6 | Probar a mano: abrir un ensayo siguiendo el procedimiento | Analista | Ensayo abierto sin intervención del DT |

### Fase 3. Hub

| ID | Tarea | Responsable | Terminado cuando |
|---|---|---|---|
| F3-1 | Desplegar el script para ensayos en la cuenta del área | DT | Un ensayo creado en ClickUp queda estructurado solo |
| F3-2 | Activar el aviso por correo ante fallos | DT | Un fallo provocado genera el correo |
| F3-3 | Extender a proyectos y entregables | DT | Los tres tipos funcionan |
| F3-4 | Llenado automático de la tabla de documentos | DT | Un archivo nuevo aparece en la tabla |

### Fase 4. Piloto INV-01

| ID | Tarea | Responsable | Terminado cuando |
|---|---|---|---|
| F4-1 | Ficha, página de entregables con líderes y registro de riesgos | DT | Publicados en Drive y ClickUp |
| F4-2 | Reunión de arranque | DT y equipo | Agenda anotada guardada |
| F4-3 | Registrar las búsquedas de literatura | DT | Consulta, fecha y exportación guardadas |
| F4-4 | Fuentes en Drive, Zotero y notebook | DT | Fecha de carga anotada en la ficha |
| F4-5 | Notas de literatura | DT | Notas clave verificadas |
| F4-6 | Protocolo v1.0 con criterios de aceptación y exclusión | DT y equipo | Publicado y aprobado |
| F4-7 | Primeros tres ensayos | Analistas | Registro completo, con fotos y lotes |
| F4-8 | Congelar los datos crudos | Líder de calidad | Carpetas en solo lectura |
| F4-9 | Análisis en Excel y su validación por script | Equipo y DT | El script confirma el Excel |
| F4-10 | Informe | Líder del entregable | Aprobado y publicado |
| F4-11 | Seguimiento quincenal con semáforo | DT y equipo | Agendas anotadas de cada sesión |

### Fase 5. Reportes y respaldo

| ID | Tarea | Responsable | Terminado cuando |
|---|---|---|---|
| F5-1 | Primer reporte de avance del equipo | Líder y analistas | Entregado al DT con la plantilla |
| F5-2 | Primer reporte del área a gerencia | DT | Entregado |
| F5-3 | Primera copia al archivo institucional | DT | Copia verificada |

### Fase 6. Cierre y extensión

| ID | Tarea | Responsable | Terminado cuando |
|---|---|---|---|
| F6-1 | Cerrar INV-01 | DT y equipo | Carpeta de cierre y lecciones aprendidas |
| F6-2 | Revisar el sistema con el equipo | DT y equipo | Lista de lo que se mantiene, cambia o elimina |
| F6-3 | Ajustar plantillas y procedimientos | DT | Versiones definitivas publicadas |
| F6-4 | Abrir un segundo proyecto en otra línea | Líder de calidad | Abierto sin ayuda del DT |
| F6-5 | Decidir si se sigue en los planes gratuitos | DT | Decisión anotada |

## 18. Riesgos

| Riesgo | Respuesta |
|---|---|
| El sistema depende del DT | Mitigar: el estado vive en Drive y ClickUp; cada entregable tiene líder; procedimientos manuales escritos |
| El hub deja de funcionar sin que se note | Mitigar: correo ante fallos y procedimiento manual equivalente |
| Archivos de Drive a nombre de cuentas personales | Mitigar: cuenta del área y copia mensual al archivo institucional |
| Se agotan los límites gratuitos de ClickUp | Evitar: sin campos personalizados; agentes agrupan actualizaciones |
| Cambian los planes gratuitos | Aceptar: el contenido vive en Drive; ClickUp solo guarda estado y enlaces |
| El equipo no adopta los registros | Mitigar: formatos de oficina conocidos y arranque con el hub |
| Un agente daña o inventa contenido | Mitigar: historial de git, datos crudos en solo lectura, revisión del DT |
| Microgestión en ClickUp | Evitar: una tarea por entregable o ensayo, nunca por actividad diaria |
| Fuga de información | Mitigar: reglas de confidencialidad, repo privado, PC compartido sin credenciales |

Oportunidad: lo que se construya para INV-01 (plantillas, hub, validadores) se reutiliza en CAL y DES sin costo adicional.

## 19. Decisiones pendientes

- Fecha de entrega del piloto.
- Dueño del repositorio en GitHub.
- Cuenta para el token de ClickUp.
- Drive en los PC con Linux: rclone o solo web.
- Destino del archivo institucional: OneDrive o SharePoint.
- Indicadores que gerencia quiere ver.

## 20. Criterios de éxito del piloto

1. El equipo abrió y registró ensayos sin intervención del DT.
2. Cualquier documento del piloto se encuentra en menos de un minuto.
3. Cada ensayo indica versión de protocolo, lotes, equipo y fotos.
4. Cada entregable tuvo un líder y un estado visible durante todo el piloto.
5. El análisis en Excel fue validado por un script.
6. El equipo entregó al menos un reporte con la plantilla, y gerencia recibió el del área.
7. Con el hub apagado, un ensayo se abrió a mano siguiendo el procedimiento.
8. El costo en licencias fue cero.
