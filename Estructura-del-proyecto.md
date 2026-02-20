## Estructura del Proyecto

```
Laravel_Ecoturismo/
├── resources/
│   ├── js/
│   │   ├── app.js              # Punto de entrada principal
│   │   ├── App.jsx             # Componente raíz antiguo (puede eliminarse)
│   │   └── react/
│   │       ├── App.jsx         # Componente principal de React
│   │       ├── main.jsx        # Configuración de rutas (ya no se usa)
│   │       ├── index.css       # Estilos globales
│   │       ├── components/     # Componentes reutilizables
│   │       ├── login/          # Página de login
│   │       ├── perfil/         # Página de perfil
│   │       ├── settings/       # Página de configuración
│   │       ├── places/         # Página de lugares
│   │       ├── comments/       # Página de comentarios
│   │       └── contact/        # Página de contacto
│   └── views/
│       └── app.blade.php       # Vista maestra que monta React
├── routes/
│   ├── web.php                 # Rutas web (API + React fallback)
│   └── api.php                 # Rutas API
└── vite.config.js              # Configuración de Vite con React
```

---

## Cómo Funciona

### 1. **Vista Maestra** (`resources/views/app.blade.php`)
Esta es la ÚNICA vista Blade que se sirve. Contiene:
- El `<div id="root"></div>` donde React se monta
- El CSRF token para las peticiones
- Datos del usuario autenticado inyectados como JavaScript

### 2. **Punto de Entrada** (`resources/js/app.js`)
- Importa React y React Router
- Define todas las rutas de la aplicación
- Monta la aplicación React en el div `#root`

### 3. **Componentes React** (`resources/js/react/`)
Todos los componentes JSX están organizados por funcionalidad:
- `App.jsx` - Página principal
- `login/page.jsx` - Login/Registro
- `perfil/page.jsx` - Perfil de usuario
- `settings/Page.jsx` - Configuración
- etc.

### 4. **Rutas** (`routes/web.php`)
Las rutas están organizadas así:
1. **Rutas de autenticación** (POST) - `/login`, `/registro`, `/logout`
2. **Rutas API** (GET, POST, PUT, DELETE) - `/reservas`, `/favoritos`, `/perfil`, etc.
3. **Fallback a React** (GET) - Todas las demás rutas sirven `app.blade.php`

---
