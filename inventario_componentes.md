# INVENTARIO DE COMPONENTES — Front-end SIGA

Este documento registra los componentes identificados a partir del prototipo de AP5 y el código desarrollado. Sirve como guía para la construcción de las plantillas y la futura migración a Tailwind CSS y Vue.js...

## 1. Átomos (Elementos básicos e indivisibles)

| Nombre del Componente | Clase / Etiqueta | Pantallas donde aparece | Estados | Requisito que atiende |
| :--- | :--- | :--- | :--- | :--- |
| **Botón Primario** | `.btn-primario` | Login, Asignación | Normal, Hover, Deshabilitado | RF-01 (Iniciar sesión), RF-03 (Guardar asignación) |
| **Botón Secundario** | `.btn-secundario` | Asignación | Normal, Hover, Deshabilitado | RF-03 (Limpiar formulario) |
| **Campo de Texto / Búsqueda** | `input[type="text"]`, `input[type="search"]` | Login, Consulta | Normal, Hover, Foco, Error, Deshabilitado | RF-01 (Usuario), RF-10 (Búsqueda avanzada) |
| **Campo de Contraseña** | `input[type="password"]` | Login | Normal, Hover, Foco, Error | RF-01 (Iniciar sesión) |
| **Campo de Hora** | `input[type="time"]` | Asignación | Normal, Hover, Foco, Error | RF-01 (Gestión de horarios sin conflictos) |
| **Lista Desplegable (Select)** | `select` | Consulta, Asignación | Normal, Hover, Foco, Error, Deshabilitado | RF-09 (Filtros), RF-03 (Asignación) |
| **Etiqueta de Campo** | `.campo label` | Login, Asignación, Consulta | Normal | RNF-09 (Accesibilidad) |
| **Mensaje de Error** | `.error-campo` | Asignación | Error (visible/oculto) | RF-03 (Validación de cruces) |
| **Enlace de Menú** | `.menu a` | Todas | Normal, Hover, Activo (`aria-current`) | Navegación principal |
| **Muestra de Leyenda** | `.muestra` | Disponibilidad | Normal (Libre, Ocupada, Mantenimiento) | RF-06 (Consulta disponibilidad) |
| **Celda de Horario** | `.celda-horario` | Disponibilidad | Normal, Hover, Libre, Ocupada | RF-06 (Calendario visual) |
| **Path de Municipio (SVG)** | `.mapa path` | Municipios | Normal, Hover, Foco | Mapa interactivo del Putumayo |


## 2. Plantillas (Layouts base)

| Nombre de la Plantilla | Archivos involucrados | Pantallas donde se usa | Requisito que atiende |
| :--- | :--- | :--- | :--- |
| **Layout Base (Header + Main + Footer)** | `base.css` (`body`, `encabezado`, `contenido`, `pie`) | Todas | RNF-05 (Interfaz de uso) |
| **Layout de Formulario Centrado** | `.formulario-angosto`, `.tarjeta` | Login | RF-01 (Iniciar sesión) |
| **Layout de Mapa y Panel** | `.mapa-dispisicion` (Grid 2fr 1fr) | Municipios | Mapa interactivo |
| **Layout de Tabla Desplazable** | `.tabla-contenedor` | Consulta, Detalle | RNF-06 (Compatibilidad móvil) |


## 3. Organismos (Componentes complejos y secciones completas)

| Nombre del Componente | Clase / Etiqueta | Pantallas donde aparece | Estados | Requisito que atiende |
| :--- | :--- | :--- | :--- | :--- |
| **Encabezado Principal** | `.encabezado` | Todas | Normal | Navegación global |
| **Menú de Navegación** | `.menu` | Todas | Normal, Hover, Activo | Navegación global |
| **Pie de Página** | `.pie` | Todas | Normal | Información institucional |
| **Contenedor de Contenido** | `.contenido` | Todas | Normal | Layout principal |
| **Tabla de Datos** | `.tabla` + `.tabla-contenedor` | Consulta, Detalle | Normal, Hover en fila, Cargando | RF-07 (Paginación), RF-04 (Horarios) |
| **Grilla Semanal de Disponibilidad** | `.grilla-semanal` | Disponibilidad | Normal, Hover en celda, Cargando | RF-06 (Calendario visual), RF-06 (Tiempo real) |
| **Mapa Interactivo (SVG)** | `.mapa` + `.mapa-dispisicion` | Municipios | Normal, Hover, Foco, Cargando | Mapa interactivo de municipios |
| **Formulario de Asignación** | `#form_asignacion` | Asignación | Normal, Error, Cargando | RF-03 (Registro y asignación) |
| **Formulario de Login** | `.formulario` | Login | Normal, Error, Cargando | RF-01 (Iniciar sesión) |



## 4. Resumen de Cobertura de Requisitos

| Requisito | Componentes involucrados | Estado |
| :--- | :--- | :--- |
| **RF-01 Iniciar sesión** | Formulario Login, Botón Primario, Campos de texto |  Implementado |
| **RF-03 Asignación** | Formulario Asignación, Selects, Inputs de hora |  Implementado (falta validación JS) |
| **RF-04 Consulta horarios** | Tabla de Datos | Implementado (falta vista instructor) |
| **RF-06 Gestión ambientes** | Grilla Semanal, Leyenda |  Implementado |
| **RF-07 Paginación** | Molécula de Paginación | Pendiente |
| **RF-08 Notificaciones** | Molécula de Alerta/Toast |   Pendiente |
| **RF-09 Búsqueda avanzada** | Barra de Filtros | Implementado |
| **RF-10 Orden de resultados** | Tabla de Datos (ordenamiento) | Pendiente |
| **Mapa interactivo** | Mapa SVG, Paths |  Implementado |
| **RNF-09 Accesibilidad** | Todos los componentes |  Parcial (faltan correcciones) |