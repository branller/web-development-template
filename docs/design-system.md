# Sistema de diseño

Esta guía define el lenguaje visual compartido del template. Agentes y desarrolladores deben seguirla al crear o modificar cualquier pantalla, componente o estado de interfaz.

## Fuentes de verdad

- Tokens globales: `src/app/globals.css`.
- Componentes y variantes disponibles: `src/components/ui`.
- Configuración de shadcn/ui: `components.json`.
- Pantalla de referencia: `src/app/page.tsx`.

Antes de diseñar o programar UI, revisa estas fuentes y las pantallas relacionadas. Extiende el sistema existente en lugar de inventar patrones aislados.

## Identidad visual y color

La interfaz usa una paleta RMR de azul como acción primaria, verde como acento, superficies marfil y texto oscuro. Los valores viven en las variables CSS de `globals.css`; los componentes deben consumir los tokens semánticos de Tailwind:

| Uso | Token |
| --- | --- |
| Fondo de página | `bg-background`, `text-foreground` |
| Superficie elevada | `bg-card`, `text-card-foreground` |
| Acción principal | `bg-primary`, `text-primary-foreground` |
| Acción secundaria | `bg-secondary`, `text-secondary-foreground` |
| Acento sutil | `bg-accent`, `text-accent-foreground` |
| Texto secundario | `text-muted-foreground` |
| Bordes y controles | `border-border`, `border-input` |
| Foco visible | `ring-ring` o estilos del componente |
| Error o acción destructiva | `destructive` y sus variantes |

- No uses colores Tailwind arbitrarios (`blue-500`, `gray-600`, etc.) ni valores hexadecimales en componentes cuando exista un token semántico.
- Mantén juntos los pares de contraste, por ejemplo `bg-primary` con `text-primary-foreground`.
- Conserva el soporte de tema claro y oscuro con tokens semánticos. No agregues overrides de color `dark:` para resolver casos que los tokens ya cubren.
- Los colores de marca (`--rmr-*`) se usan para definir el tema en `globals.css`, no como atajo para colorear componentes individuales.
- Si falta un color semántico, agrega una variable coherente para ambos temas, expón su utilidad en `@theme inline` si hace falta y documenta el nuevo uso aquí.

## Tipografía

- La familia global es Montserrat, configurada en `src/app/layout.tsx` y expuesta como `font-sans`.
- Usa la escala tipográfica y jerarquía que ya muestran las pantallas: títulos con peso semibold y tracking ajustado; texto de lectura con interlineado cómodo; etiquetas y metadatos con menor tamaño y color muted.
- Mantén una jerarquía semántica de encabezados (`h1` único por pantalla, seguido por `h2` y `h3`) además de la jerarquía visual.
- Evita valores de fuente únicos y arbitrarios. Si la escala existente no alcanza, define una convención compartida y actualiza esta guía.

## Layout y espaciado

- Reutiliza los anchos de contenido, márgenes y breakpoints de las pantallas existentes. La portada usa un contenedor `max-w-7xl`, padding horizontal progresivo y grillas que pasan a una columna en móvil.
- Usa la escala de espaciado de Tailwind y `gap-*` para separar elementos relacionados. Agrupa patrones de layout repetidos en componentes en vez de copiar valores inconsistentes.
- Diseña primero para pantallas estrechas; evita anchos fijos que provoquen desbordamiento y conserva objetivos táctiles cómodos.
- Mantén radios coherentes con `--radius` y sus derivaciones (`rounded-lg`, `rounded-xl`, `rounded-2xl`). No introduzcas radios personalizados sin una necesidad visual clara.

## Componentes e interacción

- Prioriza los componentes de `src/components/ui`; están basados en shadcn/ui y adaptados al proyecto. Revisa sus props y variantes antes de crear otro control.
- Compón componentes existentes para patrones nuevos. No reemplaces un patrón usado en otras pantallas sin motivo funcional o de accesibilidad.
- Usa `Button` con las variantes (`default`, `outline`, `secondary`, `ghost`, `destructive`, `link`) y tamaños disponibles, en vez de recrear botones con `div` o estilos locales.
- Los estilos de layout específicos pueden agregarse con `className`; los estilos de color y estados deben usar variantes y tokens semánticos.
- Incluye estados pertinentes de hover, focus-visible, active, disabled, loading y error. Los controles deben poder usarse con teclado y tener nombre accesible.
- Usa HTML semántico y etiquetas visibles o accesibles para campos. No comuniques errores o estados solo mediante color.

## Cuándo extender el sistema

Si un requerimiento no encaja con las reglas actuales:

1. Comprueba que no exista ya un token, componente o variante equivalente.
2. Elige la extensión mínima que funcione en todas las pantallas y en ambos temas.
3. Implementa la extensión en el nivel compartido apropiado (tokens globales o componente reutilizable), no como una excepción local cuando pueda generalizarse.
4. Documenta en esta guía la regla, el token o el componente nuevo y su uso.

## Revisión de cambios de interfaz

Antes de dar por terminado un cambio de UI, revisa:

- Coherencia con esta guía, `globals.css` y las pantallas relacionadas.
- Uso de componentes/variantes existentes y colores semánticos.
- Lectura, contraste, foco visible, etiquetas y uso por teclado.
- Comportamiento en móvil, tablet y escritorio, sin scroll horizontal accidental.
- Estados vacíos, error, carga o deshabilitado cuando apliquen.

Si el cambio requiere una regla nueva, actualiza esta guía en el mismo cambio.
