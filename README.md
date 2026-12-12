# Mesa de Ayuda

Sistema para registrar y atender solicitudes de soporte técnico dentro de una empresa.

## Problema (AS-IS)
- Los empleados piden soporte por WhatsApp, correo o en persona.
- Las solicitudes se pierden y nadie sabe cuántas hay pendientes.
- No hay registro de quién atendió cada caso ni cuánto demoró.

## Solución propuesta (TO-BE)
- El empleado registra su solicitud en un portal web.
- El equipo de soporte ve todas las solicitudes en un panel y se las asigna.
- Cada solicitud tiene un estado y un historial de comentarios.
- El administrador puede ver reportes de solicitudes atendidas.

## Usuarios
- Empleado: registra solicitudes y revisa su estado.
- Agente de soporte: atiende las solicitudes y cambia su estado.
- Administrador: gestiona usuarios, categorías y reportes.

## Estados de una solicitud
- Abierta -> En atención -> Resuelta -> Cerrada

## Tecnologías
- Base de datos: PostgreSQL
- Backend: Node.js + Express (API REST)
- Frontend: Angular (panel de soporte) y React (portal del empleado)
## Avance del curso
- [x] Lección 1: herramientas instaladas y primer commit
- [ ] Lección 2: proyecto en GitHub
