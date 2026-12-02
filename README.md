# Web Development Template

Plantilla para iniciar proyectos web de RMR con Next.js, React, TypeScript, Tailwind CSS y shadcn/ui. Incluye una estructura inicial, tokens de diseño y componentes para construir interfaces consistentes.

## Requisitos

- Git.
- Node.js 20.9 o posterior.
- pnpm 10 (el proyecto declara `pnpm@10.12.1` en `package.json`).

Si todavía no tienes pnpm, puedes habilitarlo con Corepack:

```bash
corepack enable
corepack prepare pnpm@10.12.1 --activate
```

Comprueba las herramientas:

```bash
node --version
pnpm --version
git --version
```

## Instalación

Clona el repositorio y entra en la carpeta:

```bash
git clone https://github.com/branller/web-development-template.git mi-proyecto
cd mi-proyecto
```

También puedes clonar por SSH si ya configuraste una clave en GitHub:

```bash
git clone git@github.com:branller/web-development-template.git mi-proyecto
cd mi-proyecto
```

Instala las dependencias y levanta el servidor de desarrollo:

```bash
pnpm install
pnpm dev
```

Abre [http://localhost:3000](http://localhost:3000). El servidor recarga la página al guardar cambios.

## Variables de entorno

La aplicación base no necesita variables de entorno para iniciar. Si una funcionalidad nueva requiere secretos o configuración, crea `.env.local` en la raíz y agrega allí las variables necesarias. No incluyas claves privadas en el código ni las subas al repositorio; los archivos `.env*` están excluidos por `.gitignore`.

## Comandos disponibles

| Comando | Para qué sirve |
| --- | --- |
| `pnpm dev` | Inicia Next.js en modo desarrollo. |
| `pnpm build` | Genera la compilación de producción. |
| `pnpm start` | Sirve la compilación; ejecútalo después de `pnpm build`. |
| `pnpm lint` | Revisa los archivos con ESLint. No modifica archivos. |
| `pnpm typecheck` | Comprueba los tipos de TypeScript sin emitir archivos. |
| `pnpm format` | Aplica Prettier a los archivos del proyecto. |
| `pnpm format:check` | Comprueba el formato sin modificar archivos. |

### Corregir problemas de lint

El proyecto no define un script `lint:fix`. Para aplicar las correcciones automáticas de ESLint, ejecuta:

```bash
pnpm exec eslint . --fix
```

Para revisar o corregir solo un archivo:

```bash
pnpm exec eslint src/app/page.tsx
pnpm exec eslint src/app/page.tsx --fix
```

ESLint solo corrige automáticamente los problemas para los que existe una solución segura. Vuelve a correr `pnpm lint` para revisar cualquier problema restante.

### Formatear código

`pnpm format` ejecuta Prettier con `--write` sobre el proyecto. Para limitar el cambio a un archivo:

```bash
pnpm exec prettier --write src/app/page.tsx
```

Para comprobar ese archivo sin editarlo:

```bash
pnpm exec prettier --check src/app/page.tsx
```

### Flujo sugerido antes de integrar cambios

```bash
pnpm lint
pnpm typecheck
pnpm format:check
pnpm build
```

Si el formato necesita cambios, puedes ejecutar `pnpm format` o aplicar Prettier al archivo modificado y luego repetir las comprobaciones.

## Componentes shadcn/ui

Los componentes de shadcn/ui se guardan como código fuente dentro del proyecto, en `src/components/ui`. La configuración está en `components.json`; los alias principales son `@/components`, `@/lib` y `@/components/ui`.

Para agregar un componente desde el registro oficial, usa el ejecutor del proyecto:

```bash
pnpm dlx shadcn@latest add card
```

Puedes agregar varios componentes en una misma ejecución:

```bash
pnpm dlx shadcn@latest add badge dialog input label separator
```

Consulta los componentes disponibles en [ui.shadcn.com/docs/components](https://ui.shadcn.com/docs/components). Revisa el código agregado y usa los tokens semánticos del proyecto (`background`, `foreground`, `primary`, `muted`, `border`, `ring`, entre otros) para mantener la interfaz alineada con el sistema visual.

## Estructura principal

```text
src/
  app/                 Páginas, layout y estilos globales de Next.js
  components/ui/       Componentes de interfaz reutilizables
  lib/                 Utilidades compartidas
docs/
  design-system.md     Reglas y referencias del sistema de diseño
```

La fuente de verdad para colores y tokens está en `src/app/globals.css`. Antes de diseñar o modificar una pantalla, consulta también `docs/design-system.md`. Las instrucciones de `AGENTS.md` aplican a agentes y desarrolladores y describen el flujo obligatorio para mantener todas las interfaces alineadas.

### Flujo para cambios de interfaz

1. Lee `AGENTS.md` y `docs/design-system.md`; revisa `src/app/globals.css`, `components.json` y componentes cercanos en `src/components/ui`.
2. Reutiliza componentes, variantes y tokens semánticos existentes antes de agregar estilos o patrones nuevos.
3. Comprueba los breakpoints principales, contraste, foco por teclado y estados de interacción relevantes.
4. Si agregas una regla, token o variante compartida, actualiza `docs/design-system.md` en el mismo cambio.

## Pruebas

Jest y su configuración están incluidos, pero `package.json` todavía no define un comando `test`. Por eso `pnpm test` no está disponible en esta plantilla. Cuando se incorpore un script de pruebas, se podrá documentar aquí el comando correspondiente.
