# Programmers

Marketplace donde empresas publican proyectos de software y programadores se postulan para hacerlos. El pago va por hitos: la empresa deja un anticipo retenido en su billetera y el dinero se libera cuando aprueba cada entrega.

Proyecto en desarrollo. Este repo junta el backend y el frontend que antes estaban en repos separados.

## Qué hace hoy

- Registro e inicio de sesión con correo o con Google, recuperación de contraseña. Tres tipos de usuario: programador, empresa y administrador.
- Empresas: crean y editan proyectos, reciben postulaciones, las aceptan o rechazan y fondean el proyecto con un anticipo del 50 % del presupuesto mínimo.
- Programadores: buscan proyectos, se postulan, arman su perfil y su portafolio.
- Hitos: se crean por proyecto, el programador entrega, la empresa aprueba o rechaza, y al aprobar se libera el pago (con comisión de la plataforma).
- Billetera con saldo retenido, historial de transacciones y métodos de pago. La recarga de saldo es de prueba, no hay pasarela de pago real.
- Conversaciones y mensajes entre empresa y programador, y lista de favoritos.
- Panel de administración: usuarios, proyectos (con restauración de borrados), categorías, métricas, ajustes del sistema y registro de actividad.

## Stack

| Parte | Tecnología |
|---|---|
| Backend | PHP 8.2+, Laravel 12, Laravel Sanctum (tokens), Laravel Socialite (Google) |
| Base de datos | MySQL 8 (las migraciones y el seeder usan SQL propio de MySQL); `docker-compose.yml` (Sail) lo trae listo |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS 4, Radix UI, React Router 7, Recharts |
| Pruebas | PHPUnit 11 (solo los tests de ejemplo de Laravel por ahora) |

## Estructura

```
.
├── Backend/              API en Laravel
│   ├── app/Http/Controllers/   Auth, proyectos, postulaciones, hitos, billetera, admin...
│   ├── app/Models/             User, Project, Application, Milestone, Wallet, Transaction...
│   ├── app/Services/           PaymentService (fondeo, comisión y liberación de pagos)
│   ├── database/migrations/
│   ├── database/seeders/       UserSeeder con usuarios demo
│   └── routes/api.php          Todas las rutas de la API, bajo /api
└── Frontend/             App en React + Vite
    └── src/
        ├── components/   Landing, login, dashboards de empresa, programador y admin
        ├── contexts/     AuthContext y ThemeContext
        └── services/     Un cliente por recurso de la API (apiClient.ts es la base)
```

## Cómo correrlo en local

Necesitas PHP 8.2+, Composer, Node.js, npm y MySQL 8 (o Docker para usar Sail).

### Backend

El `.env.example` trae SQLite, pero con SQLite fallan las migraciones y el seeder porque usan SQL propio de MySQL (`ALTER TABLE ... MODIFY COLUMN ... ENUM` y `SET FOREIGN_KEY_CHECKS`). Usa MySQL.

```bash
cd Backend
composer install
cp .env.example .env
php artisan key:generate
```

En `Backend/.env`, cambia la base de datos a MySQL y agrega la URL del frontend:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=programmers
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_clave

FRONTEND_URL=http://localhost:5173
```

`FRONTEND_URL` es a donde el backend manda al usuario después de entrar con Google y en los enlaces para restablecer la contraseña. Si no la pones, usa `http://localhost:5174`, que no es el puerto del frontend (Vite corre fijo en 5173).

Luego:

```bash
php artisan migrate --seed
php artisan serve
```

La API queda en `http://localhost:8000/api`.

Para entrar con Google, agrega también `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` y `GOOGLE_REDIRECT_URI`. No vienen en `.env.example`.

Con Docker, el backend trae Laravel Sail con MySQL: deja las variables `DB_*` como las espera Sail (`DB_HOST=mysql`), corre `./vendor/bin/sail up -d` y luego `./vendor/bin/sail artisan migrate --seed`.

### Frontend

```bash
cd Frontend
npm install
npm run dev
```

El frontend lee la URL de la API de `VITE_API_URL` en `Frontend/.env`. Si no está definida, usa `http://localhost/api`, que es la de Sail. Con `php artisan serve` ponla así:

```
VITE_API_URL=http://localhost:8000/api
```

### Usuarios de prueba

`php artisan migrate --seed` crea un administrador, una empresa, un programador y más cuentas demo. Los correos y la contraseña están en `Backend/database/seeders/UserSeeder.php`.

## Comandos útiles

| Dónde | Comando | Qué hace |
|---|---|---|
| Backend | `php artisan test` | Corre las pruebas |
| Backend | `composer dev` | Levanta servidor, cola, logs y Vite del backend a la vez |
| Frontend | `npm run build` | Revisa tipos y genera el build de producción |
| Frontend | `npm run lint` | Corre ESLint |

## Estado

- La recarga de billetera es solo para pruebas.
- Las pruebas automáticas son las de ejemplo de Laravel. La lógica de escrow, hitos y billetera se probó con los scripts sueltos de `Backend/` (`test_*.php` y los `.ps1`).
- El repo no tiene archivo de licencia todavía.
