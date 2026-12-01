# OFraud

**Plataforma colaborativa de reportes de fraude digital** · Proyecto académico del Tecnológico de Monterrey, 2025

OFraud permite reportar posibles fraudes en línea y consultar alertas de la comunidad antes de interactuar con un sitio o servicio. La app iOS reúne reportes por categoría y permite adjuntar una descripción, una URL o una imagen como evidencia. Un panel web permite al equipo de moderación revisar reportes y consultar métricas.

## Qué construimos

- **App iOS en Swift.** Listado y búsqueda de reportes, formulario para enviar evidencia y seguimiento del estado de los reportes.
- **Panel web en React y TypeScript.** Revisión de reportes, métricas y registro de acciones administrativas.
- **API en NestJS con MySQL.** Gestión de reportes, categorías, archivos adjuntos y flujos de moderación.

## Pruebas y hallazgos

José Eduardo Pérez Abundiz diseñó y documentó pruebas unitarias en Swift. En las pruebas de la app iOS se verificó que se cargaran **15 reportes de prueba** y que, ante un fallo simulado del servidor, la app ofreciera la opción de reintentar.

## English

**Community-driven digital fraud reporting platform** · Tecnológico de Monterrey academic project, 2025

OFraud helps people report suspected online fraud and check community alerts before interacting with a website or service. Its Swift iOS app lets users browse reports by category, submit supporting details or images, and track report status. A React and TypeScript dashboard supports moderation, metrics, and administrative audit logs. A NestJS API backed by MySQL manages reports, categories, attachments, and moderation workflows.

José Eduardo Pérez Abundiz designed and documented Swift unit tests. iOS testing verified that **15 test reports** loaded and that the app offered a retry option after a simulated server failure.
