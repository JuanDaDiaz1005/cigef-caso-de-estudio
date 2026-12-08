# Plataforma del Congreso Internacional de Gestión, Economía y Finanzas (CIGEF)

Caso de estudio. El código pertenece al congreso y no es público; aquí explico qué construí y cómo.

**En producción:** [congresogef.com](https://congresogef.com) · **Rol:** único desarrollador, desde los requisitos hasta la entrega formal · **Periodo:** marzo a noviembre de 2026

## El problema

El congreso tenía un sitio en WordPress y necesitaba una plataforma propia para manejar la edición completa: registro, postulaciones y su evaluación, agenda, asistencia y certificados.

## Resultados de la edición 2026

- Más de 1.100 usuarios registrados
- 133 postulaciones
- Cerca de 900 certificados emitidos

## Qué construí

- Registro, inicio de sesión y roles
- Postulaciones de ponencias y su evaluación
- Agenda, asistencia y lugares
- Certificados y memorias
- Reportes para el comité organizador
- Un gestor de contenidos para que el equipo organizador actualice textos, fechas, convocatorias, ejes temáticos e imágenes sin tocar código
- Notificaciones en tiempo real en el panel del usuario (WebSockets) y correos en segundo plano

## Arquitectura

```mermaid
flowchart LR
  U[Navegador] --> CF[Cloudflare]
  CF --> NG[Nginx + SSL]
  NG --> FE[Next.js]
  NG --> API[FastAPI]
  API --> DB[(PostgreSQL)]
  API --> RD[(Redis)]
  RD --> W[Workers de Celery]
  W --> MAIL[Correo]
  API -. notificaciones por WebSocket .-> U
```

Todos los servicios corren en contenedores Docker sobre un servidor Linux con firewall y acceso solo por SSH. Cada cambio se despliega con GitHub Actions.

## Decisiones técnicas

- **Correos en segundo plano con Redis y Celery.** Enviar cientos de correos y certificados dentro de la petición la haría lenta y frágil. Con una cola, la respuesta llega de inmediato y los envíos se reintentan si fallan.
- **Gestor de contenidos propio.** El comité cambia fechas, convocatorias y textos durante el año. Si cada cambio pasara por el desarrollador, la plataforma dependería de una sola persona y cada cambio demoraría más por que por cada uno de ellos se debe desplegar de nuevo.
- **Docker y CI/CD desde el inicio.** Con un solo desarrollador, desplegar a mano es donde más errores aparecen. Con contenedores y un pipeline, el despliegue se repite igual cada vez, también automatiza validación y pruebas asegurando que todo funcione como se espera tanto en el entorno de desarrollo como en el servidor.

## Stack

- **Backend:** Python, FastAPI, PostgreSQL, Redis, Celery, WebSockets
- **Frontend:** Next.js, TypeScript
- **Infraestructura:** Docker, Nginx, SSL, Cloudflare, firewall, acceso solo por SSH, GitHub Actions
- **Calidad:** pytest, flake8, ESLint

## Entrega

Instructivos de uso, copias de seguridad probadas y políticas de tratamiento de datos publicadas.

## Capturas

Página principal del Congreso Internacional GEF [congresogef.com](https://congresogef.com)

![Página principal](image.png)

Panel de asistencia de mi cuenta personal como asistente dentro del congreso

![Panel de asistencias de un asistente](image-1.png)

Panel de certificados de mi cuenta personal como asistente y organizador del congreso

![Panel de certificados de un asistente](image-2.png)
