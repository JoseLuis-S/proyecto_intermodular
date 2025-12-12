# Plan de Proyecto: AIFit (Artificial Intelligence Fitness)

 ## 1. Contexto y Recopilación de Información (Criterio a)

 Para el desarrollo de AIFit se ha llevado a cabo una fase de investigación centrada en dos vertientes: el estado del arte del desarrollo móvil y las necesidades del usuario de fitness.

 ### Análisis Técnico

 - Se ha recopilado información sobre las mejores prácticas actuales en el ecosistema Android.
 - Se prioriza Jetpack Compose frente a XML para nuevos proyectos.
 - Se opta por una arquitectura escalable (Clean Architecture) para desacoplar la lógica de negocio de la interfaz.

 ### Análisis de Mercado

 - Se revisaron aplicaciones de fitness existentes y se detectó una carencia en la personalización inteligente.
 - Los usuarios buscan asistentes que no solo registren datos, sino que ofrezcan feedback basado en datos (data-driven).

 ## 2. Estudio de Viabilidad Técnica (Criterio b)

 El proyecto es técnicamente viable y robusto, sustentado en un tech stack moderno y ampliamente soportado.

 - **Lenguaje y UI:** Kotlin (100%) y Jetpack Compose (Material Design 3) para una interfaz nativa y código conciso.
 - **Arquitectura:** Clean Architecture + MVVM para mantenibilidad y testeo.
 - **Datos y sincronización:** enfoque híbrido:
	 - Local: Room Database para persistencia offline.
	 - Nube: Firebase (Auth & Firestore) para autenticación y sincronización en tiempo real.
 - **Inyección de dependencias:** Hilt para reducir código repetitivo y gestionar componentes.

 ## 3. Objetivos y Alcance del Proyecto (Criterio d)

 El objetivo principal es desarrollar un asistente de fitness inteligente que sirva además como demostración de buenas prácticas de ingeniería de software.

 **Objetivos específicos:**
 - Crear una aplicación Android modular y escalable.
 - Implementar un sistema de autenticación seguro y gestión de perfiles.
 - Desarrollar un módulo de seguimiento de ejercicios (features en progreso).

 **Alcance:**
 - Desde la configuración del entorno (Gradle KTS) hasta la implementación de la capa de presentación.

 **Fuera del alcance inicial:**
 - Versión para iOS y funcionalidades avanzadas de IA generativa en la primera fase (MVP).

 ## 4. Fases del Proyecto y Plazos (Criterio c)

 | Fase | Descripción | Plazo estimado |
 |---|---|---:|
 | Fase 1: Configuración | Setup de Gradle (Version Catalogs), Git y estructura de módulos. | Semanas 1–2 |
 | Fase 2: Core & Auth | Implementación de Hilt, Room y Firebase Auth. Login y registro. | Semanas 3–5 |
 | Fase 3: Datos (Domain) | Creación de repositorios, casos de uso (UseCases) y modelos. | Semanas 6–8 |
 | Fase 4: UI & UX | Desarrollo de pantallas con Compose y navegación. | Semanas 9–11 |
 | Fase 5: Testing & Release | Pruebas unitarias, corrección de bugs y documentación. | Semana 12 |

 ## 5. Actividades Necesarias (Criterio e)

 - **Diseño de arquitectura:** Definición de capas Data, Domain y Presentation.
 - **Codificación:** Desarrollo en Kotlin usando Coroutines & Flow.
 - **Integración de backend:** Configuración de Firebase y conexión con la app.
 - **Diseño de interfaz:** Creación de componentes reutilizables en Compose (botones, tarjetas, listas).
 - **Gestión de dependencias:** Mantener `libs.versions.toml` para centralizar versiones.

 ## 6. Recursos Materiales y Personales (Criterio f)

 **Recursos personales**

 - 1 Desarrollador Android Senior (o perfil estudiante avanzado) con conocimientos en Kotlin y Arquitectura Limpia.

 **Recursos materiales (hardware)**

 - Equipo de desarrollo (PC/Mac) con capacidad para virtualización.
 - Dispositivo físico Android para pruebas de rendimiento.

 **Recursos software**

 - IDE: Android Studio (versión más reciente).
 - Control de versiones: Git & GitHub/GitLab.
 - Herramientas de diseño: Figma (para prototipado UI).

 ## 7. Necesidades de Financiación (Criterio g)

 La puesta en marcha de AIFit sigue un modelo de costes iniciales reducidos (Lean Startup), aprovechando planes gratuitos en la nube.

 - **Costes de desarrollo:** Asumidos como inversión de tiempo propio o salario del desarrollador.
 - **Infraestructura:** Firebase (Spark Plan) puede ser 0 € inicialmente dentro de ciertos límites.
 - **API externa (Retrofit):** Presupuesto reservado para integraciones futuras (estimado 0–50 €/mes según escala).
 - **Distribución:** Licencia de desarrollador de Google Play Console (pago único de $25).
