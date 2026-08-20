# Declaración de Uso de Inteligencia Artificial — IDC

Formulario web de archivo único para registrar la declaración de uso de IA en trabajos académicos del Instituto de Educación Superior Público «Diseño y Comunicación» (IDC). Reproduce el Anexo 1 del Reglamento de Uso de Inteligencia Artificial en Trabajos Académicos y añade guardado local, impresión, envío por correo y un sello QR de verificación.

Archivo principal: `declaracion-uso-ia-idc.html`.

## Contexto normativo

El formulario corresponde al Anexo 1 del Reglamento de Uso de IA del IDC. Emplea la escala AIAS de cinco niveles definida en el reglamento:

| Nivel | Denominación | Uso |
|---|---|---|
| 1 | Sin IA | Trabajo realizado íntegramente sin apoyo de IA. |
| 2 | Planificación asistida | Ideación y planificación. Requiere registro de prompts y reflexión. |
| 3 | Finalización asistida | Redacción, edición y análisis con voz propia. Requiere declaración y verificación crítica. |
| 4 | IA completa | Uso durante toda la evaluación. Requiere bitácora completa. |
| 5 | Exploración de IA | Co-creación de metodologías. Requiere codiseño docente-estudiante y reflexión ética. |

En los niveles 3, 4 y 5, la escala indica que la bitácora de prompts (Anexo 3) es exigible.

## Especialidades

Cada especialidad se selecciona en una pestaña con su color y mantiene un borrador independiente en el mismo navegador.

| Especialidad | Color |
|---|---|
| Diseño de Interiores | `#009C9D` |
| Diseño Publicitario | `#009AD3` |
| Diseño de Modas | `#E14A94` |
| Comunicación Audiovisual | `#F3A20B` |

## Secciones del formulario

El formulario se organiza en siete pantallas navegables por pestañas:

1. Identificación: trabajo, autoría, curso o programa y nivel AIAS.
2. Sección A — Herramientas utilizadas: filas con herramienta, versión o modelo y fechas.
3. Sección B — Descripción por fase: siete fases (planificación, textualización, revisión, análisis, generación de ideas, traducción, codificación) con marca Sí/No y descripción.
4. Sección C — Actividades sin IA: cinco actividades con descripción.
5. Sección D — Procedimiento de verificación: método de contraste y referencia al anexo de evidencia.
6. Sección E — Declaración y firma: aceptación de la declaración, firma y fecha.
7. Resumen: revisión de datos, barra de completitud y opciones de salida.

## Funciones

- Guardado automático por especialidad en `localStorage`.
- Barra de completitud de los campos obligatorios.
- Impresión y guardado en PDF con hoja de salida que incluye el logotipo y todas las secciones.
- Envío por correo mediante `mailto` a `c12139@utp.edu.pe`, con asunto y resumen precargados.
- Copia del resumen al portapapeles.
- Exportación e importación de una copia en formato `.json`.
- Sello QR de verificación con los datos clave y un código de control, generado sin conexión.

## Uso

Abrir `declaracion-uso-ia-idc.html` en un navegador. No requiere instalación ni servidor.

Para publicación en GitHub Pages: colocar el archivo en la rama del repositorio y habilitar Pages sobre esa rama. La página queda disponible en la URL asignada por GitHub.

## Requisitos técnicos

- Navegador con soporte de `localStorage` (Chrome, Firefox, Edge o Safari en versiones actuales).
- Las tipografías Syne, DM Sans y DM Mono se cargan desde Google Fonts; sin conexión, el formulario usa tipografías del sistema como alternativa.
- El generador de QR está embebido en el archivo; no depende de servicios externos.
- El logotipo institucional está embebido como imagen PNG en base64.

## Datos y privacidad

Los datos ingresados se guardan solo en el navegador del dispositivo, en `localStorage`. No se transmiten a ningún servidor. El envío por correo abre el cliente de correo del usuario con el resumen precargado; el usuario decide si lo envía.

## Archivos

- `declaracion-uso-ia-idc.html` — formulario completo (HTML, CSS, JavaScript y activos en un solo archivo).
- `README.md` — este documento.

## Créditos

Unidad de Investigación — Instituto de Educación Superior Público «Diseño y Comunicación».
Formato derivado del Anexo 1 del Reglamento de Uso de Inteligencia Artificial en Trabajos Académicos.
