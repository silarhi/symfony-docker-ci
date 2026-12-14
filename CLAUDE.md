# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Symfony 8.2 demonstration application showcasing continuous integration/deployment with Docker and CircleCI. The project demonstrates:

- Custom two-factor authentication implementation
- Dynamic image processing with League Glide (`/images`) and a `silarhi/picasso-bundle` showcase (`/picasso`)
- Symfony UX Icons rendered in JavaScript and React with `silarhi/ux-icons-js-bundle` (`/icons`)
- Hybrid frontend: Twig templates + React components via Symfony Reprise (Vite)
- Containerized deployment workflow
- Enterprise-grade PHP tooling (PHPStan level max, PHP-CS-Fixer, Rector)

## Development Commands

### PHP/Symfony

```bash
# Install PHP dependencies
composer install

# Run Symfony console commands
bin/console <command>

# Clear cache
bin/console cache:clear

# Lint Symfony configuration
bin/console lint:container
bin/console lint:yaml config --parse-tags
bin/console lint:twig templates
```

### Frontend Assets

pnpm is the package manager: its version is pinned by `packageManager` in `package.json`, and `pnpm-workspace.yaml` lists the dependencies allowed to run install scripts (`allowBuilds`; pnpm fails the install on a new unlisted one).

```bash
# Install JavaScript dependencies
pnpm install

# Build assets for development
pnpm dev

# Build assets for production
pnpm build

# Watch for changes
pnpm watch

# Run development server with hot reload
pnpm dev-server
```

### Code Quality

```bash
# PHP linting and static analysis
vendor/bin/php-cs-fixer fix --config=.php-cs-fixer.dist.php
vendor/bin/phpstan analyse
vendor/bin/rector process --dry-run

# JavaScript linting/formatting (Biome, biome.json)
pnpm lint                 # biome check --write assets
pnpm lint-ci              # biome check assets (no writes, used in CI)

# Markdown/YAML formatting (Prettier)
pnpm prettier

# Both
pnpm format               # pnpm lint && pnpm prettier

# Unused files/dependencies
pnpm knip

# TypeScript
pnpm typecheck
```

### Docker

```bash
# Build Docker image
docker build -t silarhi/symfony-docker-ci .

# Build with version metadata
docker build \
  --build-arg APP_VERSION=1.0.0 \
  --build-arg GIT_COMMIT=$(git rev-parse --short HEAD) \
  -t silarhi/symfony-docker-ci .
```

### Git Hooks

The project uses Husky for pre-commit hooks that run:

- Biome (`check --write`) on JS/JSX/TS/JSON/SCSS files
- Prettier on MD/YAML files
- PHP-CS-Fixer on PHP files
- Twig-CS-Fixer on Twig templates

## Architecture

### Two-Factor Authentication Flow

The application implements a custom 2FA system using multiple authenticators:

1. **LoginFormAuthenticator** (src/Security/LoginFormAuthenticator.php)
    - Handles initial username/password authentication
    - First authenticator in the chain

2. **TwoFactorsAuthenticator** (src/Security/TwoFactorsAuthenticator.php)
    - Validates TOTP codes using Google2FA
    - Second authenticator in the chain
    - Grants `ROLE_2FA_SUCCEED` in `createToken()` upon successful 2FA completion
    - Works in conjunction with DoubleAuthentificationListener

3. **DoubleAuthentificationListener** (src/EventListener/DoubleAuthentificationListener.php)
    - Manages 2FA workflow via a `kernel.request` listener (`#[AsEventListener]`)
    - Redirects the protected page to `/setup-2FA` while the token lacks `ROLE_2FA_SUCCEED`
    - The setup page (`SecurityController::setup()`) keeps the QR code secret in the session

**Key Implementation Detail**: The security system uses a custom role `ROLE_2FA_SUCCEED` to track 2FA completion status. This role is granted dynamically by `TwoFactorsAuthenticator` and checked by the event listener to protect sensitive routes.

### Image Processing

The application uses League Glide for on-the-fly image manipulation:

- **AssetsController** (src/Controller/AssetsController.php) - Serves images via `/assets/{path}` route
- **AssetExtension** (src/Twig/AssetExtension.php) - Provides `app_asset()` Twig function (signed URLs to the `asset_url` route)
- Images are processed dynamically based on URL parameters (resize, crop, filters, etc.)
- Security: Routes are protected with HMAC signatures to prevent manipulation

### Frontend Architecture

**Hybrid Approach**:

- Server-rendered Twig templates for main application structure
- React components for interactive features (e.g., index page with API data)
- Stimulus controllers for progressive enhancement
- Hotwire Turbo for SPA-like navigation

**Entry Point** (vite.config.ts, `build.rollupOptions.input`): a single `app` entry (base.html.twig). The page scripts
are lazy Stimulus controllers (`/* stimulusFetch: 'lazy' */` above the class): Vite splits each into its own chunk, loaded
when its `data-controller` element first appears, React included:

- `index` (`assets/js/controllers/index_controller.tsx`) - React-based homepage
- `icons-*` (`assets/js/controllers/icons_*_controller.ts`) - UX Icons JS showcase; its React components live in
  `assets/js/icons-showcase/`

**Icons**: `silarhi/ux-icons-js-bundle` dumps the local icons of `assets/icons/` into `assets/js/icons/` on cache warmup, or with `bin/console ux-icons-js:dump`, as by-night.fr and offre-parrainages.fr do. The dump is committed (`index.js`, `loaders.js`, `icons/` and their types), so the frontend builds and type-checks without PHP: commit it again after adding an SVG or changing `ux_icons` (prod dumps into `var/icons` instead, see `config/packages/silarhi_ux_icons_js.yaml`). It is imported from `@/js/icons` and `@/js/icons/loaders`. Add an icon by importing it, then `bin/console ux:icons:lock` (or `ux:icons:import lucide:<name>`).

**Build Process**:

- Vite compiles assets to `public/build/`; the `@symfony/reprise` plugin writes `entrypoints.json` + `manifest.json` there
- Content-hashed filenames in every mode (Vite default)
- Development (`pnpm dev` / `pnpm watch`, `--mode development`): sourcemaps on, no minification
- PurgeCSS (PostCSS) strips unused Tabler selectors based on `templates/**/*.twig` and `assets/js/**`
- SCSS compiled with dart-sass
- React JSX via `@vitejs/plugin-react`

### Dependency Injection & Services

The application follows Symfony's autowiring conventions:

- Services in `src/` are auto-registered and autowired
- Configuration in `config/services.yaml`
- No manual service definitions needed for standard services

## Code Quality Standards

### PHP Standards

- **PSR-12** coding style via PHP-CS-Fixer with Symfony ruleset
- **PHPStan level max** - Maximum static analysis strictness
- **Header comments** - All PHP files must include SILARHI copyright header
- **Strict types** - Use `declare(strict_types=1);` in all PHP files
- **Import optimization** - Global namespace imports for classes

### PHP-CS-Fixer Configuration

Notable rules from `.php-cs-fixer.dist.php`:

- Symfony ruleset with risky rules enabled
- Concatenation with one space: `'hello' . ' world'`
- Native function invocation optimization
- Global namespace imports for classes
- Alpha-sorted imports

### JavaScript/TypeScript Standards

- Biome (`biome.json`, React domain) for linting and formatting JS/TS and SCSS: 4-space indent, single quotes, no semicolons
- Prettier only for Markdown/YAML
- React 19 with hooks patterns
- TypeScript, `strict` (`tsconfig.json` for `assets/`, `tsconfig.node.json` for `vite.config.ts`); no `any`, no `@ts-ignore`, no `prop-types`
- Declarations for untyped code live in `assets/types/` (Turbo events)
- Stimulus targets and values are typed with `declare readonly fooTarget: HTMLElement`
- `@/js/icons` is typed by the committed `.d.ts` files of the dump
- `@tabler/core/js/src/*` is typed from Tabler's `dist/types/src/` (`paths` in `tsconfig.json`): its raw `.ts` sources do not compile under our options

## CI/CD Pipeline

### CircleCI Workflow

Located in `.circleci/config.yml`:

**Build Job**:

1. Checkout code
2. Build Docker image with version metadata
3. Tag as `latest` for main branch
4. Push to Docker Hub (silarhi/symfony-docker-ci)

**Deploy Job** (main branch only):

- SSH to production server
- Execute `deploy.sh` script

### GitHub Actions

Located in `.github/workflows/continuous-integration.yml`:

**Lint Job**:

- Biome (`pnpm lint-ci`), Knip (`pnpm knip`) and TypeScript (`pnpm typecheck`); needs `composer install` first (`@symfony/ux-turbo` is `file:vendor/...`)
- Runs on PRs and pushes to `main`

**QA Checks**:

- Uses Laminas CI matrix for multi-environment testing
- Symfony console linting (container, YAML, Twig) and composer validate/normalize (`.laminas-ci.json`)
- PHP static analysis

**CI passed**: gate job requiring `matrix`, `qa` and `lint`

## Configuration Notes

### Security Configuration

- **Password hashing**: Plaintext (demo only - not for production!)
- **User provider**: In-memory with single test user (test/test)
- **Firewall**: Custom authenticator chain for 2FA
- **Access control**: `/setup-2FA` requires `ROLE_USER`
- **CSRF protection**: Enabled with header check for Turbo

### HTTP Cache

The public pages extend `App\Controller\AbstractController` and carry
`#[Cache(maxage: 0, smaxage: self::SHARED_MAX_AGE, public: true, staleWhileRevalidate: self::SHARED_MAX_AGE)]` (5
minutes on the CDN). `App\EventListener\PublicCacheListener` keeps them public for a visitor without a session cookie,
although the navbar's `is_granted()` reads the token, and adds an ETag (304 on revalidation), as offre-parrainages.fr
and by-night.fr. Keep the HTML of a page the same from one render to the next: `dom_id()` rather than `random()`.

### Environment Variables

Required for deployment (see config/packages/twig.yaml and Dockerfile):

- `APP_VERSION` - Application version (injected during build)
- `GIT_COMMIT` - Git commit hash (injected during build)
- `APP_ENV` - Environment (prod/dev/test)

### Docker Multi-Stage Build

The Dockerfile (base `silarhi/php-apache:8.6-frankenphp-alpine` + `node:26-alpine`) uses a multi-stage build:

1. **php_base**: PHP image + extensions (exif, gd: the QR code of the 2FA setup is an SVG)
2. **php_builder**: Install PHP dependencies with Composer
3. **node_deps**: `pnpm install` (needs `vendor/` for `@symfony/ux-turbo`)
4. **node_builder**: Build frontend assets with Vite (Symfony Reprise), the icons from their committed dump; copies `templates/` for PurgeCSS
5. **Final stage**: Combine artifacts, optimize autoloader, warm cache and the icon cache (`ux:icons:warm-cache`)

The final image runs FrankenPHP in worker mode (`FRANKENPHP_CONFIG="import symfony-worker-native.Caddyfile"`, as
cerfahub.fr), as `www-data`: services live across requests, so keep them stateless. `docker/php.ini` is copied as
`zz-app.ini`, after the base image's `app.ini` (opcache, realpath cache).

The build process:

- Uses `--classmap-authoritative` for production optimization
- Warms Symfony cache before deployment
- Creates `.env.local.php` for environment variable caching
- Excludes `assets/` (except `assets/icons/`, read by `ux_icon()`) and `docker/` directories from final image

## File Structure

```
src/
├── Controller/        # HTTP request handlers
├── EventListener/     # Symfony event listeners (2FA logic, public HTTP cache)
├── Form/             # Symfony form types (2FA activation)
├── Security/         # Authenticators (login + 2FA)
└── Twig/             # Custom Twig extensions (asset URLs)

templates/            # Twig templates
├── base.html.twig   # Main layout with navigation
├── security/        # Login, 2FA setup pages
├── default/         # Homepage templates
├── images/          # Glide demo page
├── picasso/         # Picasso bundle showcase
├── icons/           # UX Icons JS showcase
└── components/      # Twig components

assets/
├── js/
│   ├── app.ts       # Main TypeScript entry
│   ├── component/   # Reusable React components
│   ├── icons/       # Icons dumped by silarhi/ux-icons-js-bundle (committed, never edited)
│   ├── icons-showcase/ # React components of the /icons showcase
│   └── controllers/ # Stimulus controllers
├── icons/           # UX Icons SVG files (lucide/ imported from Iconify)
└── scss/            # Stylesheets

config/
├── packages/        # Bundle configurations
├── routes/          # Routing configuration
└── services.yaml    # Service container config
```

## Testing Strategy

**Current State**: No automated tests present in this demo application.

**For Production**: Would typically include:

- PHPUnit for unit/integration tests
- Symfony's WebTestCase for functional tests
- Jest/React Testing Library for JavaScript tests

## Common Patterns

### Adding a New Route

1. Add route attribute to controller method
2. Create corresponding Twig template
3. Update navigation in `templates/base.html.twig` if needed

### Adding a New React Component

1. Create component in `assets/js/component/`
2. Mount it from a lazy Stimulus controller in `assets/js/controllers/` (see `index_controller.tsx`)
3. Add `{{ stimulus_controller('…') }}` on its element in the Twig template: no new entry point

### Modifying Security Configuration

The 2FA implementation is tightly coupled across three components:

- `src/Security/TwoFactorsAuthenticator.php`
- `src/EventListener/DoubleAuthentificationListener.php`
- `config/packages/security.yaml`

Changes to authentication flow require updates to all three.

## Deployment

**Production deployment** (via CircleCI on main branch):

1. Docker image built with version tags
2. Image pushed to Docker Hub
3. SSH deployment to production server
4. Server pulls new image and restarts containers

**Version management**:

- Docker tag: `1.{CIRCLE_BUILD_NUM}`
- Main branch also tagged as `latest`
- Version displayed in footer of all pages
