# Requerimientos previos

- Git
- MySQL
- React vite
- PHP
- Laravel

# Clonación del repositorio
se copia el link del repositorio creado en git el cual es: https://github.com/Juanjo200701/Laravel_Ecoturismo.git
## Para iniciar el proyecto:

### Primera vez (Instalación)

```bash
# Instalar dependencias
composer install
npm install

# Configurar entorno
copy .env.example .env
php artisan key:generate
php artisan migrate
```

### Iniciar servidores

**Opción más fácil (un solo comando):**
```bash
npm run serve
```

**O manualmente (dos terminales):**

Terminal 1:
```bash
php artisan serve
```

Terminal 2:
```bash
npm run dev
```

### Abrir navegador

Ir a: **http://localhost:8000**

---

## ¿Qué cambió?

- Ahora el frontend es 100% React
- Las validaciones están en los controllers (backend)
- Ya no necesitas las vistas `.blade.php` (excepto `app.blade.php`)
- Es una Single Page Application (SPA)

---

