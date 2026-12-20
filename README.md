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
| Base de datos | SQLite por defecto en `.env.example`; `docker-compose.yml` (Sail) trae MySQL 8 |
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

Necesitas PHP 8.2+, Composer, Node.js y npm.

### Backend

```bash
cd Backend
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite   # si usas SQLite, que es lo que trae .env.example
php artisan migrate --seed
php artisan serve
```

La API queda en `http://localhost:8000/api`.

Para entrar con Google, agrega a `Backend/.env` las variables `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` y `GOOGLE_REDIRECT_URI`. No vienen en `.env.example`.

Si prefieres Docker, el backend trae Laravel Sail con MySQL: cambia las variables `DB_*` de `.env` a MySQL, corre `./vendor/bin/sail up -d` y luego `./vendor/bin/sail artisan migrate --seed`.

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
