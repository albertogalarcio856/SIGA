# ESTANDAR.md — Estándar de codificación del equipo

Este documento define las reglas de codificación acordadas por el equipo para el desarrollo del front-end del proyecto SIGA — Sistema de Gestión de Ambientes e Instructores.
 Todo integrante debe seguirlas para mantener un código limpio, consistente y mantenible.




Estructura de carpetas del proyecto:

El repositorio sigue la estructura base de un proyecto. La organización es la siguiente:
SIGA/
├── frontend/
│   ├── public/                 # Archivos estáticos que no procesa Vite (favicon, etc.)
│   └── src/
│       ├── estilos/            # Hojas de estilo CSS
│       │   ├── variables.css   # Tokens de diseño (colores, tipografía, espaciados)
│       │   ├── base.css        # Estilos globales y layout general
│       │   ├── componentes.css # Componentes atómicos y moleculares
│       │   └── layout.css      # Estructura de maquetación
│       └── views/              # Vistas de la aplicación
│           └── es/             # Vistas en español
│               ├── asignacion.html
│               ├── consulta-cursos.html
│               ├── detalle-curso.html
│               ├── disponibilidad.html
│               ├── login.html
│               └── municipios.html
├── ESTANDAR.md                 # Este archivo
├── Mapa_de_Putumayo.svg        # Recurso SVG del mapa
├── README.md                   # Documentación general
├── index.html                  # Archivo principal de entrada (Vite)
└── mapa.txt                    # Archivo de texto de apoyo
.....