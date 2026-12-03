# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

1. **Sobre el Problem Statement:** el needfinding (2.2.3) respalda el problema planteado. El 100 % de los especialistas QA/QC trabaja con un esquema mixto de documentación física y digital, y el 67 % tiene dificultades para buscar o integrar información de distintas fuentes; en Producción, el 100 % sigue los lotes con registros físicos o formularios, el 67 % usa Excel y el 67 % tiene dificultades para reconstruir el historial completo de un lote. En la validación (5.3.2), los seis entrevistados ejecutaron los flujos que se les asignaron —documentos, desviaciones, CAPA y liberación de lotes en QA/QC; órdenes, lotes, materias primas, IoT e incidencias en Producción—, lo que respalda que DoofPlus reúne en una sola plataforma lo que hoy está disperso. El criterio de éxito del 80 % de consultas resueltas en la plataforma corresponde a los seis meses posteriores al lanzamiento, por lo que aún no se comprueba.
2. **Assumptions frente al comportamiento real:** de usuario, se confirmó que QA/QC es usuario principal (Julia, Mariana y Domingo ejecutaron los flujos QA-2 y QA-3 y consideraron que la plataforma puede ser una buena opción para su área) y que Producción valora la comunicación rápida con Calidad (Alberto y Mariela destacaron el chat integrado). Se confirmó parcialmente que Producción necesita una vista consolidada del lote: Alberto la usó, pero indicó que el detalle del lote carece de información clave. Las assumptions de negocio (precio de US$ 199 a 599, urgencia por las inspecciones de DIGEMID, decisión de compra del jefe de QA e integración con ThingsBoard) no se contrastaron en las sesiones; solo Jorge manifestó intención de adoptar la plataforma.
3. **Hypothesis Statements:** ninguna hipótesis puede darse por confirmada con seis sesiones sin medición de tiempos ni de uso real.
    - H1 (−50 % en la búsqueda de documentación): parcial. Julia, Mariana y Domingo recorrieron el repositorio de documentos y sus versiones vigentes, y Julia, el flujo de aprobación con firma; no se midió el tiempo.
    - H2 (−40 % en la liberación y la trazabilidad): parcial. Los tres entrevistados de Producción consultaron lotes, y Alberto señaló que su detalle es insuficiente (problema #5). En QA/QC, Mariana y Domingo revisaron la trazabilidad de un lote y su liberación con firma electrónica (QA-6), y pidieron más orientación (#11) y un PDF con el historial completo del lote (#14). En el Sprint 4, la plataforma no deja liberar un lote con desviaciones que Calidad no ha dispuesto; no se midió el tiempo.
    - H3 (90 % de desviaciones cerradas con causa raíz y CAPA a tiempo): parcial. Julia, Mariana y Domingo revisaron una desviación y el seguimiento de sus acciones CAPA, y se pidió un formulario guiado para las acciones preventivas (#10). Desde el Sprint 4, una desviación no se cierra sin causa raíz, ni sin CAPA si es mayor o crítica, y una incidencia registrada en Producción abre su desviación en Calidad; el cierre a tiempo aún no es medible.
    - H4 (−80 % en la preparación de auditorías): no comprobada; ninguna sesión preparó un paquete de evidencias. Solo hay indicios: se pidió especificar los límites al reportar o generar documentos (#7) y exportar en un solo PDF el historial de un lote (#14).
    - H5 (uso diario de al menos el 70 % de los usuarios): no medible aún; Jorge la consideró muy útil para su trabajo diario.
    - H6 (cero errores de transcripción en planta): no medible aún; Mariela revisó el monitoreo IoT y los equipos, y Jorge, las incidencias.
    - H7 (−40 % en la espera de aprobaciones de Calidad): no comprobada; el chat valorado mejora la comunicación, pero las solicitudes de aprobación no se probaron, y Domingo pidió avisos por correo para las firmas urgentes (#13).
    - H8 (100 % de auditorías de DIGEMID sin observaciones críticas): no comprobable hasta contar con auditorías reales; solo se observó el flujo de aprobación con firma en QA-2.
4. **Criterios de éxito (Lean UX) y heurísticas:** los seis entrevistados ejecutaron los flujos asignados. En 5.3.3 se registraron catorce problemas: uno de severidad 3 (la primera petición al API puede tardar cerca de un minuto por el plan gratuito de Render), trece de severidad 2 y ninguno de severidad 4. El problema #3 (Swagger UI con `http://localhost:8080` y la versión 1.3.0) se corrigió en la TB2: la documentación toma la versión del proyecto y la URL pública del API. Los criterios numéricos del Problem Statement (80 %, 50 %, 80 % y 10 laboratorios) corresponden a los seis meses posteriores al lanzamiento y no se midieron. La muestra de seis sesiones es pequeña, así que estos resultados son formativos.
5. **Producto final:** se entregaron el Website (GitHub Pages) y la Web Application (Firebase Hosting), conectada a los RESTful Web Services en Spring Boot desplegados en Render, con sus seis bounded contexts. Los RESTful Web Services se integran con Niubiz en modo de pruebas, con SendGrid y con ThingsBoard, y cubren el ciclo de calidad de un lote (incidencia, desviación, CAPA y liberación con firma electrónica) y el acceso y la suscripción de cada laboratorio. Las cuentas de prueba permiten recorrer los tres entornos sin registrar un laboratorio.

### Recomendaciones

1. **Corto plazo:** corregir el problema de severidad 3 (mostrar que el sistema se está conectando y usar un plan de hosting que no suspenda el servicio) y los de severidad 2: idioma según el navegador, saturación de las pantallas de Producción, detalle del lote, agrupación de resultados, límites en los formularios, proveedores registrados, guías para usuarios nuevos, avisos de firmas urgentes y exportación del historial del lote.
2. **Validación:** validar con usuarios las tareas que ninguna sesión ejecutó (invitar a un integrante, gestionar la suscripción y registrar una incidencia que abre su desviación) y ampliar las sesiones de cada segmento, midiendo tiempos para contrastar H1, H2, H4 y H7. Dado que WhatsApp es un canal habitual de los entrevistados, evaluar los avisos por ese canal además del correo.
3. **Modelo de negocio:** contrastar con laboratorios reales el rango de precios (US$ 199 a 599) y quién decide la compra, y hacer pilotos con 2 o 3 laboratorios para medir los criterios de éxito de seis meses.

### Evolución del producto

La versión entregada en la TB2 cubre el ciclo de calidad de un lote, el acceso por invitación y la suscripción de cada laboratorio. A partir de ella, el producto puede evolucionar en estas líneas:

1. **Alertas en tiempo real:** publicar las alertas de IoT Monitoring y las desviaciones críticas por WebSocket, para que lleguen a la Web Application sin recargar la página, y enviarlas también por correo con SendGrid según las preferencias de cada usuario.
2. **Segundo factor con Authenticator App:** reemplazar el código de verificación personal por códigos TOTP generados por una aplicación como Google Authenticator, o enviados por correo en cada inicio de sesión.
3. **Límites del plan por dispositivo:** asociar cada sensor y equipo a su laboratorio y a su planta, para aplicar el límite de dispositivos IoT del plan Standard Lab de la misma forma que hoy se aplica el límite de usuarios.
4. **Renovación automática:** guardar de forma segura el medio de pago en Niubiz y cobrar cada periodo en la fecha de renovación, en lugar de que el administrador pague cada periodo.
5. **Pagos reales con Niubiz:** al afiliar DoofPlus como comercio, configurar sus credenciales para que la integración, hoy en modo de pruebas, cobre en producción sin cambiar el código.
6. **Indicadores y reportes desde el API:** exponer los indicadores de calidad y de producción por rango de fechas y generar el reporte regulatorio mensual en PDF en el servidor, para que la Web Application deje de calcularlos con los registros que consulta.
7. **Auditoría en modo lectura:** filtrar el audit trail por rango de fechas y dar al auditor interno un acceso de solo lectura a las evidencias, con cada intento de edición registrado.

## Video About-The-Team

### Resumen del video

El video About-The-Team presenta una síntesis del proceso de trabajo desarrollado por el equipo a lo largo del proyecto. Combina imágenes y video de sesiones reales de trabajo con una narración en voz en off que guía al espectador por las etapas principales: la organización del equipo, la distribución de roles, el desarrollo de las actividades y los resultados obtenidos. De este modo muestra la dinámica colaborativa y la manera en que se abordaron los desafíos del proyecto.

Además, el video incluye el testimonio ante cámara de cada participante, quien describe las actividades que realizó, el logro de los outcomes planteados y las competencias que desarrolló durante la experiencia. Estos testimonios aportan una mirada personal y complementan la visión global del trabajo en equipo, y muestran el aprendizaje alcanzado de forma individual y colectiva.

**Duración total:** [00:09:12]

### Cuadro de video representativo

[![About-The-Team](https://img.youtube.com/vi/U-Wlk2l3wbA/maxresdefault.jpg)](https://www.youtube.com/watch?v=U-Wlk2l3wbA)

*Cuadro representativo del video About-The-Team.*

### Pauta de secuencias de contenido

| N.º | Sección / Secuencia                        | Tiempo de inicio (hh:mm:ss) | Descripción breve                                                                                                                                                                                                      |
|:---:|--------------------------------------------|:---------------------------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  1  | Introducción / Presentación del equipo     |          00:00:00           | Startup IngesCompany, desarrolladora de Doofplus, empezamos escuchando a los usuarios, haciendo entrevistas, oyendo sus problemas, gracias a esto se pudo hacer el needfinding, para luego pasar a DDD               |
|  2  | Proceso de trabajo del equipo (voz en off) |          00:00:19           | Una explicación del trabajo realizado a lo largo del curso, se menciona lo desarrollado en el sprint 1, sprint 2 y el sprint 3. Además, de mencionar brevemente de lo que desarrollará en el sprint 4                  |
|  3  | Testimonio de Marcelo Angulo               |          00:04:15           | Trabajó en las entrevistas con los segmentos objetivos. Además, se encargó de la programación del bounded context Monitoring. <br> Para el outcome: trabajó comunicandose de forma clara tanto en oral como en escrito |
|  4  | Testimonio de Yhoshua Cobades              |          00:05:13           | Trabajó en los aspectos de Domain Driven Design (Lenguaje Ubicuo), se encargó de los bounded context Quality y Manufacturing. <br> Para el outcome: expuso en el diseño del dominio                                    |
|  5  | Testimonio de Ricardo Flores               |          00:06:25           | Trabajó en las entrevistas de segmentos por producción. se encargó del bounded context Quality. <br> Para el outcome: presentó el sprint planning por escrito.                                                         |
|  6  | Testimonio de Daniel Rojas                 |          00:07:18           | Diseñó la arquitectura C4, diagramas c4, se encargó del bounded context Subscriptions. <br> Para el outcome: se encargó de explicar a sus compañeros sobre el código que implementaba.                                 |
|  7  | Testimonio de Rodolfo Zavaleta             |          00:08:10           | Presentó al equipo, trabajó en la arquitectura del código de la Web Application, se encargó del bounded context Manufacturing y Shared. <br> Para el outcome: expuso el proyecto a un público de negocio.              |

### Enlaces del video

| Plataforma | URL                                                                                                                                                                                                                                                                                                                     | Uso |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----|
| Microsoft Stream | https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241f733_upc_edu_pe/IQDAODnF4cJATq3fvJ5N25dXAbNuKp45yHqBcpQGjiZQMS4?e=MVjjbN&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D | Versión publicada |
| YouTube | https://youtu.be/U-Wlk2l3wbA                                                                                                                                                                                                                                                                              | Versión incrustada en el Landing Page |


