# 🎮 Obby BETA UPDATE

> **Juego de parkour multijugador con progresión épica, sistema de niveles dinámicos y experiencia PWA instalable**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue?logo=typescript)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18.0+-61dafb?logo=react)](https://react.dev/)
[![PWA](https://img.shields.io/badge/PWA-Installable-purple)](https://web.dev/progressive-web-apps/)
[![Node.js](https://img.shields.io/badge/Node.js-18+-green?logo=node.js)](https://nodejs.org/)

## 🌟 Características Principales

### 🎯 Gameplay
- ✨ **Niveles Dinámicos**: Generación procedural de obstáculos
- 🏆 **Sistema de Progresión**: Badges, trofeos y desafíos diarios
- ⚡ **Mecánicas Fluidas**: Parkour, saltos, deslizamientos
- 🎁 **Power-ups Especiales**: Habilidades únicas y temporales

### 🌐 Multijugador
- 👥 **Cooperativo en Tiempo Real**: Juega con amigos
- 💬 **Chat Integrado**: Comunicación en vivo
- 🏅 **Leaderboards Globales**: Rankings y estadísticas
- 🎨 **Personalización de Avatar**: Cosméticos y skins

### 🎨 Diseño
- 🎭 **3 Ambientes Temáticos**: Cyberpunk, Naturaleza, Fantasía
- 💫 **Efectos de Partículas**: Visuales profesionales con Three.js
- 🎬 **Animaciones Suaves**: Transiciones épicas
- 🌈 **Interfaz Moderna**: Diseño responsive y accesible

### 📱 PWA
- 📲 **Instalable**: Funciona como app nativa
- 🔌 **Offline**: Acceso sin conexión
- ⚡ **Ultra Rápido**: Caché inteligente
- 🔔 **Notificaciones**: Alertas de desafíos y amigos

### 🛠️ Técnico
- 🏗️ **TypeScript Strict**: Tipado 100%
- ⚙️ **Node.js Backend**: API REST con Express
- 🗄️ **PostgreSQL**: Base de datos robusta
- 🔐 **Autenticación**: JWT + OAuth2
- 🚀 **Docker**: Containerizado

## 📋 Tabla de Contenidos

- [Instalación](#instalación)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Tecnologías](#tecnologías)
- [Guía de Desarrollo](#guía-de-desarrollo)
- [API Documentation](#api-documentation)
- [Contribuir](#contribuir)
- [Licencia](#licencia)

## 🚀 Instalación

### Requisitos Previos
- Node.js 18+
- npm o yarn
- PostgreSQL 14+
- Git

### Pasos

\`\`\`bash
# 1. Clonar repositorio
git clone https://github.com/uli999122/Obby-BETA-UPDATE.git
cd Obby-BETA-UPDATE

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env
# Editar .env con tus valores

# 4. Inicializar base de datos
npm run db:setup

# 5. Iniciar en desarrollo
npm run dev

# 6. Acceder
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
# Admin: http://localhost:5000/admin
\`\`\`

## 📁 Estructura del Proyecto

\`\`\`
Obby-BETA-UPDATE/
├── frontend/                    # 🎨 React + TypeScript
│   ├── src/
│   │   ├── components/         # Componentes reutilizables
│   │   │   ├── Player/
│   │   │   ├── GameBoard/
│   │   │   ├── UI/
│   │   │   └── Effects/
│   │   ├── pages/              # Rutas principales
│   │   │   ├── Home.tsx
│   │   │   ├── Game.tsx
│   │   │   ├── Leaderboard.tsx
│   │   │   └── Profile.tsx
│   │   ├── services/           # API calls
│   │   ├── hooks/              # Custom hooks
│   │   ├── context/            # Context API
│   │   ├── styles/             # Tailwind + CSS
│   │   ├── assets/             # SVG, imágenes, audio
│   │   ├── lib/                # Utilidades
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── public/
│   │   ├── manifest.json       # PWA Manifest
│   │   ├── service-worker.ts
│   │   ├── icons/              # Iconos app
│   │   └── assets/
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── package.json
│
├── backend/                     # ⚙️ Node.js + Express + TypeScript
│   ├── src/
│   │   ├── routes/             # Rutas API
│   │   │   ├── auth.ts
│   │   │   ├── users.ts
│   │   │   ├── games.ts
│   │   │   ├── leaderboard.ts
│   │   │   └── chat.ts
│   │   ├── controllers/        # Lógica de negocio
│   │   ├── models/             # Esquemas de BD
│   │   ├── middleware/         # Autenticación, validación
│   │   ├── services/           # Servicios reutilizables
│   │   ├── utils/              # Funciones auxiliares
│   │   ├── database/           # Conexión y migrations
│   │   ├── websocket/          # WebSocket para multijugador
│   │   ├── config/             # Configuración
│   │   ├── server.ts
│   │   └── index.ts
│   ├── tests/                  # Tests unitarios y E2E
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── tsconfig.json
│   └── package.json
│
├── shared/                      # 📦 Código compartido
│   ├── types/                  # TypeScript interfaces
│   ├── constants/              # Constantes globales
│   └── utils/                  # Funciones compartidas
│
├── docs/                        # 📚 Documentación
│   ├── API.md
│   ├── ARCHITECTURE.md
│   ├── GAMEPLAY.md
│   └── CONTRIBUTING.md
│
├── .github/
│   ├── workflows/
│   │   ├── tests.yml
│   │   ├── deploy.yml
│   │   └── lint.yml
│   └── ISSUE_TEMPLATE/
│
├── .docker/
│   ├── frontend.Dockerfile
│   └── backend.Dockerfile
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── tsconfig.json
├── package.json
└── CONTRIBUTING.md
\`\`\`

## 🛠️ Tecnologías

### Frontend
- **React 18** - UI library
- **TypeScript 5** - Type safety
- **Vite** - Build tool ultra rápido
- **Tailwind CSS** - Estilos
- **Three.js** - Gráficos 3D
- **Framer Motion** - Animaciones
- **Redux Toolkit** - State management
- **Socket.io Client** - Real-time
- **Zustand** - Estado global
- **Zod** - Validación de tipos

### Backend
- **Node.js 18** - Runtime
- **Express.js** - Framework web
- **TypeScript** - Type safety
- **PostgreSQL 14** - Base de datos
- **Prisma ORM** - Database access
- **Socket.io** - WebSocket
- **JWT** - Autenticación
- **Zod** - Validación
- **Jest** - Testing
- **Winston** - Logging

### DevOps
- **Docker** - Containerización
- **Docker Compose** - Orquestación local
- **GitHub Actions** - CI/CD
- **ESLint** - Linting
- **Prettier** - Formateo
- **Husky** - Git hooks

## 🎮 Guía de Desarrollo

### Ejecutar en Desarrollo

\`\`\`bash
# Terminal 1: Backend
cd backend
npm run dev

# Terminal 2: Frontend
cd frontend
npm run dev

# Terminal 3 (Opcional): DB
npm run db:studio
\`\`\`

### Scripts Disponibles

\`\`\`bash
# Frontend
npm run dev          # Iniciar desarrollo
npm run build        # Build para producción
npm run preview      # Previsualizar build
npm run lint         # Lint código
npm run format       # Formatear código
npm run test         # Ejecutar tests
npm run type-check   # Verificar tipos

# Backend
npm run dev          # Iniciar servidor
npm run build        # Compilar TypeScript
npm run test         # Tests unitarios
npm run test:e2e     # Tests E2E
npm run db:setup     # Inicializar BD
npm run db:migrate   # Ejecutar migraciones
npm run db:seed      # Datos de prueba
\`\`\`

## 📡 API Documentation

Ver [API.md](docs/API.md) para documentación completa.

### Endpoints Principales

\`\`\`
POST   /api/auth/register        - Registro
POST   /api/auth/login           - Login
POST   /api/auth/refresh         - Refresh token
GET    /api/users/:id            - Perfil usuario
PUT    /api/users/:id            - Actualizar perfil
GET    /api/games                - Listar juegos
POST   /api/games/create         - Crear juego
GET    /api/leaderboard          - Rankings
GET    /api/challenges           - Desafíos
POST   /api/chat/send            - Enviar mensaje
\`\`\`

## 📱 PWA Features

- ✅ Service Worker precacheable
- ✅ Offline-first architecture
- ✅ Install prompt
- ✅ Web app manifest
- ✅ Push notifications
- ✅ Background sync

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (\`git checkout -b feature/amazing-feature\`)
3. Commit tus cambios (\`git commit -m 'Add amazing feature'\`)
4. Push a la rama (\`git push origin feature/amazing-feature\`)
5. Abre un Pull Request

Ver [CONTRIBUTING.md](CONTRIBUTING.md) para más detalles.

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver [LICENSE](LICENSE) para más detalles.

## 📧 Contacto

- **GitHub**: [@uli999122](https://github.com/uli999122)
- **Issues**: [Reportar bug](https://github.com/uli999122/Obby-BETA-UPDATE/issues)
- **Discussions**: [Preguntas?](https://github.com/uli999122/Obby-BETA-UPDATE/discussions)

---

**Hecho con ❤️ por la comunidad. ¡Síguenos para actualizaciones!** 🚀
