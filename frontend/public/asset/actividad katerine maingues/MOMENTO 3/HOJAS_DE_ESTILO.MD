# Hojas de Estilo del Equipo (SIGA)

Este documento describe la arquitectura CSS utilizada en el front-end del proyecto, basada en el diseño atómico y el uso de variables CSS para mantener la consistencia visual.

## Estructura de archivos

1. **`variables.css`**: Contiene los *design tokens* (colores de la marca, tipografías, espaciados, radios de borde y sombras). Ningún otro archivo debe tener colores en código hexadecimal duro; todo debe usar `var(--nombre-variable)`.
2. **`base.css`**: Aplica un reseteo de estilos (`box-sizing`), define los estilos globales del `body`, tipografía base, enlaces, y la estructura principal (`header`, `nav`, `main`, `footer`). También incluye estilos de accesibilidad como `:focus-visible` y el enlace "Saltar al contenido".
3. **`componentes.css`**: Aquí se definen los componentes reutilizables (átomos, moléculas y organismos) como botones, formularios, tablas, la grilla semanal de disponibilidad, el mapa SVG interactivo y el panel de información. Se utilizan clases descriptivas (kebab-case) y estados (`:hover`, `:focus`, `[aria-pressed]`).
4. **`layout.css`**: Contiene las reglas de maquetación específicas para distribuir elementos en la página (ej. la tarjeta de Login, la barra de filtros y el grid del mapa).

## Metodología
- **Diseño Atómico:** Los estilos se organizan de lo más pequeño (variables) a lo más complejo (organismos).
- **Mobile First:** Aunque se usan `@media (max-width)` para ajustes específicos, la base está pensada para fluir en cualquier tamaño.
- **Nomenclatura:** Clases en `kebab-case` (ej. `.btn-primario`, `.celda-horario`).