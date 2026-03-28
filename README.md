# 🎯 Brasa Criolla — Frontend Moderno

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/) [![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?logo=vite&logoColor=white)](https://vite.dev/) [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-6EE7B7?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/) [![TanStack Query](https://img.shields.io/badge/TanStack_Query-5-FF4154?logo=tanstack&logoColor=white)](https://tanstack.com/query/latest) [![Zustand](https://img.shields.io/badge/Zustand-4.2-8DD6F9?logo=zustand&logoColor=white)](https://zustand-docs.pmnd.rs/) [![Socket.IO](https://img.shields.io/badge/Socket.IO-5-010101?logo=socket.io&logoColor=white)](https://socket.io/)

Aplicación frontend de Brasa Criolla diseñada para operar en tiempo real la experiencia completa del restaurante: POS, cocina, inventario y administración.

---

## 🧩 Overview

- Experiencia de cliente y staff diseñada como SPA altamente responsiva.
- Comunicación bidireccional con el backend para pedidos, estados de cocina y notificaciones urgentes.
- Componentes diseñados con [shadcn/ui](https://ui.shadcn.com/) para mantener consistencia visual.

---

## ⚙️ Stack Principal

1. **UI Layer:** React 19 + shadcn/ui + Tailwind CSS.
2. **Base:** Vite con TypeScript y ESlint/Prettier preconfigurados.
3. **Estado y datos:** Zustand para estados locales/complejos y TanStack Query para caché de datos.
4. **Navegación y tiempo real:** React Router y Socket.IO Client.
5. **Utilidades:** Gestión de hooks reutilizables, servicios HTTP y helpers con focus en DX.

---

## 🧲 Características clave

- Interfaz moderna, accesible y optimizada para tablets/TPV.
- Flujos orientados a cocina y sala con dashboards reutilizables.
- Actualizaciones en vivo gracias a WebSockets.
- Estrategia modular para onboarding rápido de nuevos desarrolladores.

---

## 🏗️ Evolución de la Arquitectura

| Antes (Legacy) | Ahora (Modern Stack) |
| --- | --- |
| Monolito con Blade/Blade-like y estados en PHP | SPA React 19 con estado local/desacoplado y hooks compartidos |
| Renderizado completo en servidor sin reactividad | React + Vite con hot reload y transición sobre componentes composables |
| Estado disperso y difícil de testear | Zustand + TanStack Query dejando más lógica fuera de componentes |
| Dependencia fuerte en plugins de Laravel (XAMPP, MySQL) | API real con PostgreSQL y WebSockets gestionados por backend dedicado |
| Infraestructura lenta para cambios de UI | Vite + shadcn/ui + Tailwind para un pipeline de diseño mantenible |

---

## 🧱 Estructura destacada (`src/`)

```tree
src/
├── components/     # Atómicos, layouts y sistemas de UI (shadcn/ui + Tailwind)
├── pages/          # Vistas principales roladas desde React Router
├── hooks/          # Hooks personalizados para formularios, sockets, etc.
├── services/       # Adaptadores de fetch/Axios y clientes de Socket.IO
├── store/           # Zustand slices + lógica de persistencia local
├── routes/          # Definición de rutas y guards de acceso
└── utils/           # Helpers de formato, validaciones y constantes compartidas
```

---

## ⚡️ Tiempo real

Socket.IO Client mantiene la pista de: ordenes en vivo, estados de cocina, bloqueo de mesas y notificaciones push para el staff.

---

## 🛠️ Comandos principales

```bash
# Instala dependencias
npm install

# Levanta el servidor de desarrollo
npm run dev

# Build para producción
npm run build
```

---

## ✨ Contribución

¿Quieres colaborar? Sigue estos pasos:
1. Lee `CONTRIBUTING.md` (si existe) para entender flujos de git y estándares.
2. Crea una rama descriptiva (`feature/ui-dashboard`, `fix/socket-retries`).
3. Ejecuta `npm run lint` y `npm run test` antes de abrir PR.
4. Describe claramente cambios en el PR y actualiza documentación si es necesario.

---

## 📬 Contacto

- Slack / Discord interno del equipo Brasa Criolla.
- Correo: ¡pregunta al equipo de DevOps o PM para obtener el canal directo!
- Para emergencias de despliegue, mensaje directo a `@thinkcode`.

Gracias por contribuir a una experiencia digital impecable para Brasa Criolla.
