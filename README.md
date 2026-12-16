<p align="center">
  <img src="logo.png" alt="CySec" width="400">
</p>

**Diagnóstico inicial y seguimiento de ciberseguridad para PyMEs**

Desarrollé CySec como herramienta de escritorio para analistas que trabajan con pequeñas y medianas empresas. Permite registrar qué se revisó en cada visita, reunir las evidencias y preparar un informe que ayude al cliente a decidir qué resolver primero.

## Cómo se usa

1. **Evaluación.** El analista registra los datos de la empresa y sus equipos. Un cuestionario guía la revisión de accesos, copias de seguridad y protección de los equipos.
2. **Hallazgos.** Para cada problema, el analista indica la gravedad, adjunta evidencias y propone una acción. En Windows también puede consultar el estado de Microsoft Defender.
3. **Informe.** CySec genera un PDF con los resultados y las recomendaciones. El puntaje resume las respuestas al cuestionario. El analista revisa las comprobaciones técnicas por separado.
4. **Seguimiento.** Cada recomendación puede convertirse en una tarea con responsable, prioridad y fecha límite. En la siguiente visita, el analista puede comparar ambas evaluaciones.

## Ejemplo de una evaluación

Una empresa hace copias de seguridad todas las noches. Cuando el analista pregunta cuándo fue la última vez que alguien logró recuperar un archivo, el equipo no encuentra registro de una prueba.

En CySec, el analista puede documentar esa falta de evidencia y proponer una prueba de restauración. En la siguiente visita, consulta la tarea pendiente, registra el resultado y deja constancia de lo que cambió en el informe.

*El ejemplo es ficticio.*

## Sobre el proyecto

CySec nació como proyecto de mi práctica profesionalizante en Seguridad Informática. Usé Python, PySide6 para la interfaz y SQLite para el almacenamiento local.

Este repositorio contiene únicamente la presentación del proyecto. El código fuente y los archivos de instalación son privados.

© 2026 Mauro Pérez. Todos los derechos reservados.
