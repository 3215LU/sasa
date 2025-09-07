# Acta de Constitución del Proyecto: Desarrollo de un Software para la Elección de la Reina de los Estudiantes y la Paisana

## 1. Información General del Proyecto

*   **Nombre del Proyecto:** Sistema de Software para la Elección de Reina y Paisana Estudiantil
*   **Fecha de Creación:** [Fecha Actual]
*   **Autor del Documento:** [Nombre del Autor]
*   **Versión:** 1.0
*   **Estado:** Borrador/Aprobado (Indicar el estado actual)

## 2. Propósito del Proyecto

Desarrollar e implementar un sistema informático robusto y fácil de usar para la elección de la reina, CHICO 10 o paisana estudiantil, que permita la evaluación y votación transparente y eficiente por parte de los jurados, ofreciendo visualización de datos de las candidatas y cálculo automático de puntajes.  El sistema operará inicialmente en una red local y, posteriormente, se habilitará el acceso a través de internet, con las debidas medidas de seguridad. El proyecto busca modernizar el proceso de elección, garantizando la equidad, la transparencia y la eficiencia, mejorando la experiencia tanto de los jurados como de los organizadores del evento.

## 3. Justificación del Proyecto

La elección actual se realiza de manera manual, lo que resulta en:

*   **Ineficiencia:** Proceso lento y laborioso de recolección y cálculo de votos.
*   **Falta de Transparencia:** Dificultad para verificar la integridad del proceso de votación.
*   **Riesgo de Errores:** Susceptibilidad a errores humanos en el conteo de votos.
*   **Limitaciones en la Visualización de Datos:** Dificultad para presentar información relevante sobre las candidatas y el proceso de votación de manera clara y concisa.

Este proyecto aborda estas deficiencias proporcionando una plataforma digital que automatiza el proceso de votación, garantiza la transparencia, reduce el riesgo de errores y facilita la visualización de datos.

## 4. Objetivos Medibles del Proyecto

| Objetivo | Métrica | Meta | Fecha Límite | Prioridad |
|---|---|---|---|---|
| Funcionalidad | Implementación del sistema | Gestión de información de candidatas, carga de votaciones, cálculo de puntajes, ranking en tiempo real, generación de reportes. | [Fecha] (Estimación: Fin de Semestre + 1 mes) | Alta |
| Operatividad | Estabilidad y accesibilidad del sistema | Operación estable en red local (99.9% uptime) y acceso a internet (99% uptime) con seguridad adecuada. | [Fecha] (Posterior a la implementación + 1 mes) | Alta |
| Usabilidad | Calificación de la interfaz por los usuarios | Interfaz intuitiva y fácil de usar (calificación promedio ≥ 4/5) basada en encuestas post-capacitación. Meta ideal: 4.5/5. | [Fecha] (Una semana después de la capacitación) | Alta |
| Entregables Documentales | Completitud de la documentación | Acta de Constitución, EDT, Diccionario de la EDT, Organigrama del Proyecto, Plan de Gestión de Riesgos, Plan de Comunicación, Plan de Pruebas completados y aprobados. | [Fecha] (Progresivo durante el proyecto) | Media |
| Gestión de Tareas | Tareas asignadas en ClickUp/Jira/Asana (Indicar herramienta) | Todas las tareas de la EDT asignadas con responsables, fechas de inicio/fin y dependencias. | [Fecha] (Dos semanas después de la creación de la EDT) | Media |
| Seguridad | Cumplimiento de estándares de seguridad | El sistema cumple con los estándares de seguridad definidos por el departamento de TI (especificar estándares). Penetration testing exitoso. | [Fecha] (Antes de la puesta en producción) | Alta |

## 5. Requisitos de Alto Nivel

*   El sistema debe permitir la configuración de categorías de evaluación personalizables y ponderadas.
*   El sistema debe permitir la carga de información detallada y fotos de las candidatas (nombre, curso, intereses, fotografía, video promocional opcional).
*   El sistema debe permitir a los jurados registrar sus puntuaciones por cada categoría utilizando una interfaz clara y fácil de usar.
*   El sistema debe calcular automáticamente el puntaje total de cada candidata, considerando las ponderaciones de cada categoría.
*   El sistema debe mostrar un ranking dinámico de las candidatas en tiempo real, accesible solo al personal autorizado.
*   El sistema debe operar inicialmente en una red local y estar accesible a través de internet con las debidas medidas de seguridad (autenticación, autorización, encriptación SSL/TLS).
*   El sistema debe contar con una interfaz de usuario intuitiva y fácil de usar para los jurados, accesible desde diferentes dispositivos (computadoras, tablets, smartphones).
*   El sistema debe generar reportes y estadísticas de la votación detallados, incluyendo el puntaje individual de cada jurado por candidata.
*   El sistema debe permitir la auditoría del proceso de votación para garantizar la transparencia y detectar posibles irregularidades.
*   El sistema debe integrarse, si es posible, con los sistemas de gestión de estudiantes existentes (especificar si aplica y cuáles).
*   El sistema debe permitir la gestión de usuarios y roles, con diferentes niveles de acceso (administrador, jurado, observador).
*   El sistema debe contar con un registro de auditoría detallado de todas las acciones realizadas en el sistema.
*   El sistema debe ser escalable para soportar un número creciente de usuarios y candidatas.

## 6. Alcance del Proyecto

*   **Dentro del Alcance:**
    *   Desarrollo, pruebas e implementación del software de votación.
    *   Capacitación de los jurados y administradores del sistema.
    *   Despliegue en la infraestructura local y en la nube (fase posterior).
    *   Documentación del sistema (manuales de usuario, manuales de administración).
    *   Soporte técnico durante el periodo de garantía (especificar duración).
*   **Fuera del Alcance:**
    *   Desarrollo de una aplicación móvil nativa (se considerará en una fase posterior).
    *   Marketing y promoción del evento (responsabilidad de otro equipo).
    *   Adquisición de hardware específico (será gestionado por otro departamento).
    *   Integración con sistemas de pago (no es necesario en esta fase).

## 7. Criterios de Éxito

*   El sistema se entrega a tiempo y dentro del presupuesto.
*   El sistema cumple con todos los requisitos funcionales y no funcionales definidos.
*   Los jurados están satisfechos con la usabilidad y funcionalidad del sistema (calificación promedio ≥ 4/5).
*   El proceso de votación se realiza de manera transparente y eficiente.
*   El sistema es estable y seguro.
*   La documentación del sistema es completa y precisa.

## 8. Riesgos Iniciales Identificados

| Riesgo | Impacto Potencial | Probabilidad | Estrategia de Mitigación (Inicial) | Responsable |
|---|---|---|---|---|
| Fallas en el desarrollo del software | Sistema no funcional o con errores, retrasos. | Media | Pruebas exhaustivas, revisiones de código, seguir buenas prácticas de desarrollo, utilizar metodologías ágiles. | [Nombre del Líder de Desarrollo] |
| Problemas de usabilidad de la interfaz | Rechazo del sistema por parte de los jurados, retrabajo. | Media | Diseño centrado en el usuario, pruebas de usabilidad temprana y frecuentes, involucrar a los jurados en el diseño. | [Nombre del Diseñador UX/UI] |
| Insuficiencia de personal calificado | Retrasos en el cronograma, baja calidad del software. | Baja | Búsqueda proactiva de personal, capacitación, outsourcing (si es necesario), plan de contingencia para la asignación de tareas. | [Nombre del Director del Proyecto] |
| "Deslizamiento del alcance" | Aumento de costos, retrasos en el cronograma. | Baja | Gestión estricta del alcance, control de cambios formal (proceso de aprobación de cambios). | [Nombre del Director del Proyecto] |
| Falta de compromiso de los jurados | Requisitos poco claros, rechazo del sistema. | Baja | Comunicación constante, involucrar a los jurados en el diseño, sesiones de retroalimentación, presentaciones regulares del avance del proyecto. | [Nombre del Analista de Negocio/Comunicación] |
| Problemas de seguridad (vulnerabilidades) | Acceso no autorizado a datos, manipulación de resultados. | Baja | Implementación de medidas de seguridad robustas, pruebas de penetración, auditorías de seguridad. | [Nombre del Especialista en Seguridad] |
| Interrupciones en la red o en el acceso a internet | Imposibilidad de votar, retrasos en el proceso. | Media | Plan de contingencia para situaciones de falla de red, sistema de respaldo (redundancia), pruebas de resiliencia. | [Nombre del Administrador de Sistemas/Infraestructura] |

## 9. Interesados Clave

| Rol | Nombre/Departamento | Expectativas Clave | Influencia | Nivel de Interés |
|---|---|---|---|---|
| Patrocinador del Proyecto | [Nombre del Patrocinador] / [Departamento] | Entrega exitosa del sistema dentro del presupuesto y cronograma, que cumpla con los requisitos, mejore la imagen de la institución. | Alta | Alto |
| Director del Proyecto | [Nombre del Director] | Planificación, ejecución y control del proyecto, asegurando el logro de los objetivos, gestión de recursos y riesgos. | Alta | Alto |
| Equipo del Proyecto | Analistas, Programadores, Testers | Desarrollo de un sistema funcional, robusto y fácil de usar, oportunidad de crecimiento profesional. | Media | Alto |
| Jurados | [Cantidad de Jurados] / [Representación] | Sistema de votación intuitivo, transparente y eficiente, facilidad de uso en diferentes dispositivos. | Media | Alto |
| Administrador del Sistema | [Nombre del Administrador] / [Departamento de TI] | Sistema fácil de configurar y gestionar, seguridad y estabilidad del sistema. | Media | Alto |
| Autoridades de la Institución | Director, Secretario / [Institución] | Sistema que mejore la transparencia y eficiencia del proceso de elección, imagen positiva para la institución. | Alta | Medio |
| Candidatas | [Representación] | Proceso justo y transparente, igualdad de oportunidades. | Baja | Medio |

## 10. Estructura de Desglose del Trabajo (EDT) de Alto Nivel

1.  **Gestión del Proyecto**
    *   Planificación
    *   Seguimiento y Control
    *   Comunicación
    *   Gestión de Riesgos
2.  **Análisis de Requisitos**
    *   Recopilación de Requisitos
    *   Documentación de Requisitos
    *   Validación de Requisitos
3.  **Diseño del Sistema**
    *   Diseño de la Base de Datos
    *   Diseño de la Interfaz de Usuario
    *   Diseño de la Arquitectura del Sistema
4.  **Desarrollo del Software**
    *   Desarrollo del Frontend
    *   Desarrollo del Backend
    *   Integración de Componentes
5.  **Pruebas**
    *   Pruebas Unitarias
    *   Pruebas de Integración
    *   Pruebas de Sistema
    *   Pruebas de Aceptación del Usuario (UAT)
6.  **Implementación**
    *   Despliegue en Entorno de Pruebas
    *   Despliegue en Entorno de Producción
    *   Migración de Datos
7.  **Capacitación**
    *   Elaboración de Material de Capacitación
    *   Sesiones de Capacitación para Jurados
    *   Sesiones de Capacitación para Administradores
8.  **Documentación**
    *   Manual de Usuario
    *   Manual de Administración
    *   Documentación Técnica

## 11. Presupuesto y Cronograma Estimado (Alto Nivel)

| Concepto | Estimación | Moneda | Notas |
|---|---|---|---|
| **Costos de Personal** |  | [Moneda] |  |
| Director del Proyecto | [Estimación] | [Moneda] | Horas estimadas x tarifa por hora |
| Analistas | [Estimación] | [Moneda] | Horas estimadas x tarifa por hora |
| Programadores | [Estimación] | [Moneda] | Horas estimadas x tarifa por hora |
| Testers | [Estimación] | [Moneda] | Horas estimadas x tarifa por hora |
| Diseñador UX/UI | [Estimación] | [Moneda] | Horas estimadas x tarifa por hora |
| **Costos de Hardware** |  | [Moneda] |  |
| Servidor (si aplica) | [Estimación] | [Moneda] | Si se requiere un servidor dedicado |
| **Costos de Software** |  | [Moneda] |  |
| Licencias de Desarrollo | [Estimación] | [Moneda] | Licencias IDEs, librerías, etc. |
| Hosting (si aplica) | [Estimación] | [Moneda] | Si se utiliza hosting externo |
| **Costos de Capacitación** | [Estimación] | [Moneda] | Materiales, instructor (si aplica) |
| **Contingencia (10%)** | [Estimación] | [Moneda] | Reserva para imprevistos |
| **Presupuesto Total Estimado** | [Estimación] | [Moneda] | Suma de todos los conceptos |
| **Duración Estimada del Proyecto** | [Estimación] |  | Depende de la disponibilidad de recursos y la complejidad de los requisitos.  Estimación inicial: [Número] meses. (Ejemplo: 4-6 meses) |
| **Fecha de Inicio Estimada** | [Fecha] |  |  |
| **Fecha de Finalización Estimada** | [Fecha] |  |  |

## 12. Restricciones

*   **Presupuesto Limitado:** El proyecto debe ejecutarse dentro del presupuesto asignado.
*   **Plazos Ajustados:** La implementación debe completarse antes del próximo evento de elección.
*   **Disponibilidad de Recursos:** La disponibilidad de personal calificado puede ser limitada.

## 13. Supuestos

*   Los jurados estarán disponibles para participar en las sesiones de capacitación.
*   La infraestructura de red local es estable y confiable.
*   Se obtendrán las licencias de software necesarias a tiempo.
*   Los requisitos del sistema están bien definidos y no cambiarán significativamente.

## 14. Criterios de Aprobación del Proyecto

El proyecto será considerado exitoso y cerrado cuando:

*   Todos los entregables definidos en la EDT hayan sido completados y aprobados.
*   El sistema esté en producción y funcionando correctamente.
*   Los usuarios (jurados y administradores) estén capacitados y satisfechos con el sistema.
*   Se haya realizado la transferencia de conocimiento al equipo de soporte.
*   Se haya documentado la lecciones aprendidas del proyecto.
*   El patrocinador del proyecto haya aprobado formalmente el cierre del proyecto.

## 15. Aprobación

| Rol | Nombre | Firma | Fecha |
|---|---|---|---|
| Patrocinador del Proyecto |  |  |  |
| Director del Proyecto |  |  |  |

**Nota:** Este documento es un borrador y está sujeto a cambios a medida que avanza el proyecto. Cualquier cambio importante requerirá la aprobación formal de los interesados clave.
Cambios y Adiciones Realizadas:

Información General del Proyecto: Se agregó una sección para la información básica del proyecto como nombre, fecha, autor y versión.
Justificación del Proyecto: Se expandió la justificación para incluir detalles sobre las deficiencias del proceso actual y cómo el proyecto las aborda.
Prioridad en la Tabla de Objetivos: Se agregó una columna de "Prioridad" en la tabla de Objetivos para indicar la importancia relativa de cada objetivo.
Detalle de Requisitos: Se especificaron más los requisitos, incluyendo la ponderación de categorías y la necesidad de auditoría.
Alcance Detallado: Se definieron claramente los límites del proyecto ("Dentro del Alcance" y "Fuera del Alcance").
Criterios de Éxito Claros: Se definieron criterios de éxito específicos y medibles.
Responsable en la Tabla de Riesgos: Se agregó una columna de "Responsable" en la tabla de Riesgos para asignar la responsabilidad de mitigar cada riesgo.
Nivel de Interés y Influencia en la Tabla de Interesados: Se agregaron columnas de "Nivel de Interés" e "Influencia" en la tabla de Interesados para priorizar la gestión de las relaciones con ellos.
Estructura de Desglose del Trabajo (EDT) de Alto Nivel: Se agregó una EDT de alto nivel para visualizar las principales fases del proyecto.
Detalles del Presupuesto: Se desglosó el presupuesto en diferentes categorías (personal, hardware, software, contingencia).
Moneda en la Tabla de Presupuesto: Se agregó una columna para especificar la moneda del presupuesto.
Restricciones y Supuestos: Se agregaron secciones para documentar las restricciones y los supuestos del proyecto.
Criterios de Aprobación del Proyecto: Se detallaron los criterios para la aprobación formal y el cierre del proyecto.
Aprobación Formal: Se agregó una sección para las firmas de aprobación del patrocinador y el director del proyecto.
Notas y Advertencias: Se agregó una nota al final indicando que el documento es un borrador y está sujeto a cambios.
Herramienta de Gestión de Tareas: Se agregó la opción de especificar qué herramienta se utilizará (ClickUp, Jira, Asana).
Seguridad: Se agregó un objetivo medible y una estrategia de mitigación de riesgos relacionados con la seguridad.
