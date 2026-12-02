# Instrucciones para agentes y desarrolladores

## Interfaces

Estas reglas aplican a toda interfaz nueva o modificada en el template:

1. Antes de diseñar, consulta `docs/design-system.md`, `src/app/globals.css`, `components.json` y los componentes de `src/components/ui`. Inspecciona también la pantalla existente más cercana como referencia.
2. Usa shadcn/ui y los componentes del proyecto primero. Reutiliza sus variantes; no recrees controles o patrones visuales con markup local si ya existe un componente apropiado.
3. Usa los tokens semánticos del proyecto para color, superficie, borde, texto y foco. No agregues colores arbitrarios si un token existente sirve.
4. Mantén coherentes tipografía, jerarquía, espaciado, radios, estados de interacción y comportamiento responsive con el sistema documentado.
5. Si falta una regla, un token o una variante necesaria, extiéndelo de forma compartida para claro y oscuro, y documenta el cambio en `docs/design-system.md`.
6. Antes de terminar, revisa la interfaz en móvil, tablet y escritorio, además de accesibilidad básica y estados pertinentes. Si modificas una regla visual del proyecto, actualiza la guía en el mismo cambio.

No reemplaces patrones existentes sin una razón funcional, de accesibilidad o de consistencia mejor documentada.
