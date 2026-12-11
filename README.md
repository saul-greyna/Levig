# Levig

> Sitio web corporativo de LEVIG Seguridad Privada, S.A. de C.V., empresa de seguridad privada en León, Guanajuato, México.

[![GitHub issues](https://img.shields.io/github/issues/saul-greyna/Levig?style=flat-square)](https://github.com/saul-greyna/Levig/issues)
[![GitHub stars](https://img.shields.io/github/stars/saul-greyna/Levig?style=flat-square)](https://github.com/saul-greyna/Levig/stargazers)
[![GitHub license](https://img.shields.io/github/license/saul-greyna/Levig?style=flat-square)](https://github.com/saul-greyna/Levig/blob/main/LICENSE)
[![Laravel](https://img.shields.io/badge/Laravel-12.x-ff2d20?logo=laravel)](https://laravel.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06b6d4?logo=tailwindcss)](https://tailwindcss.com/)
[![PHP](https://img.shields.io/badge/PHP-8.2-777bb4?logo=php)](https://www.php.net/)

---

## Tabla de contenidos

- [Acerca del proyecto](#acerca-del-proyecto)
- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Rutas](#rutas)
- [Diseño personalizado](#diseño-personalizado)
- [Contribución](#contribución)
- [Licencia](#licencia)

---

## Acerca del proyecto

**LEVIG Seguridad Privada** es una empresa de seguridad privada con sede en León, Guanajuato, México. Este sitio web sirve como presencia digital institucional de la empresa, mostrando sus servicios, clientes y permisos oficiales de operación.

---

## Características

- **Sitio institucional** con diseño profesional y responsive
- **Sección de clientes** mostrando comunidades residenciales protegidas
- **Permisos oficiales** de operación municipal y estatal
- **Tipografía personalizada:** Lexend Deca
- **Colores personalizados:** Paleta de tonos tierra/dorado
- **SEO básico:** robots.txt, estructura semántica

---

## Tecnologías

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| Laravel | ^12.0 | Framework PHP backend |
| PHP | 8.3 | Lenguaje del servidor |
| MySQL | 8.4 | Base de datos |
| phpMyAdmin | 5.2 | Administración de la base de datos |
| Tailwind CSS | ^3.4 | Framework CSS utility-first |
| Vite | ^7.0.4 | Build tool y dev server |
| Docker | — | Contenedores de desarrollo |
| Blade | — | Motor de plantillas |

---

## Estructura del proyecto

```
Levig/
├── artisan                       # CLI de Laravel
├── composer.json
├── package.json
├── postcss.config.js
├── tailwind.config.js            # Tema personalizado + fuente Lexend Deca
├── vite.config.js
├── app/
│   └── Http/
│       └── Controllers/
│           ├── HomeController.php        # Ruta /
│           └── NosotrosController.php    # Ruta /nosotros
├── public/
│   ├── fonts/Lexend_Deca/        # Fuente personalizada
│   ├── icons/                    # Logos SVG (horizontal y vertical)
│   └── images/                   # Fotos de empresa y clientes
├── resources/
│   ├── css/app.css               # Directivas Tailwind + @font-face
│   ├── js/
│   │   ├── app.js
│   │   └── bootstrap.js          # Setup de Axios
│   └── views/
│       ├── components/
│       │   └── layout.blade.php  # Layout principal (navbar + footer)
│       ├── home/
│       │   └── index.blade.php   # Página de inicio (281 líneas)
│       └── nosotros/
│           └── index.blade.php   # Página Nosotros (93 líneas)
├── routes/
│   └── web.php                   # 2 rutas: / y /nosotros
├── database/
│   └── migrations/               # Esquema de la base de datos
├── docker/
│   └── entrypoint.sh             # Instala dependencias y arranca Laravel + Vite
├── Dockerfile                    # PHP 8.3-fpm + Node 24
└── docker-compose.yml            # 3 servicios: app, mysql, phpmyadmin
```

---

## Requisitos previos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (incluye Docker Compose)

Para ejecución sin Docker (opcional): PHP 8.3, Composer 2, Node.js ≥ 24, npm y MySQL 8.4.

---

## Instalación

### Desarrollo local con Docker

```bash
# 1. Clonar
git clone https://github.com/saul-greyna/Levig.git
cd Levig

# 2. Configurar entorno
cp .env.example .env
```

Los valores por defecto de `.env.example` ya están alineados con `docker-compose.yml`:

```env
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=levig
DB_USERNAME=root
DB_PASSWORD=root
```

```bash
# 3. Levantar contenedores
# La primera vez instala dependencias, genera APP_KEY y ejecuta migraciones.
docker compose up -d --build
```

Servicios disponibles:

| Servicio | URL |
|----------|-----|
| App (Laravel) | http://localhost:8000 |
| Vite (HMR) | http://localhost:5173 |
| phpMyAdmin | http://localhost:8080 |
| MySQL | `localhost:3306` |

### Desarrollo local sin Docker (opcional)

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

---

## Uso

### Desarrollo

```bash
# Docker (recomendado): Laravel + Vite arrancan juntos
docker compose up -d

# Ver logs
docker compose logs -f app

# Detener
docker compose down

# Sin Docker
composer dev
```

### Build de producción

```bash
npm run build
```

### Pruebas

```bash
composer test
```

---

## Rutas

| Ruta | Controlador | Descripción | Estado |
|------|-------------|-------------|--------|
| `GET /` | HomeController | Página de inicio | ✅ Completo |
| `GET /nosotros` | NosotrosController | Quiénes somos | ✅ Completo |
| `GET /servicios` | — | Servicios | ❌ Pendiente |
| `GET /clientes` | — | Clientes | ❌ Pendiente |
| `GET /permisos` | — | Permisos oficiales | ❌ Pendiente |

---

## Diseño personalizado

### Paleta de colores (Tailwind)

| Nombre | Color | Hex |
|--------|-------|-----|
| primary | Beige claro | `#d9d7be` |
| secondary | Oliva suave | `#c6c4a2` |
| tertiary | Oro oliva | `#a29e60` |
| quaternary | Oro oscuro | `#8e874d` |
| quinary | Oliva profundo | `#7a703b` |

### Fuente

- **Lexend Deca** — variable weight TTF, incluida en `public/fonts/`

---

## Contribución

Las contribuciones son bienvenidas. Para cambios grandes, por favor abre un issue primero.

1. Haz fork del repositorio
2. Crea una rama para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. Haz commit de tus cambios (`git commit -m 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## Licencia

Distribuido bajo la licencia MIT. Consulta `LICENSE` para más información.

---

**Desarrollado por [Saul Greyna](https://github.com/saul-greyna)**
