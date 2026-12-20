# Aleix Sales Segura · Portfolio

Portfolio personal hecho con [Astro](https://astro.build). Reúne quién soy, las tecnologías con las que trabajo, mi formación y mis proyectos.

**Web:** [https://aleixss-lab.github.io/aleixs/](https://aleixss-lab.github.io/aleixs/)

## Secciones

| Sección | Qué contiene |
| :--- | :--- |
| Portada | Mi nombre y enlaces a GitHub, LinkedIn y Discord. |
| About me | Presentación: estudio el CFGS de Desarrollo de Aplicaciones Multiplataforma (DAM) en el Institut Baix Camp y me interesan el backend, las bases de datos y el hardware. |
| I code with | IDEs, frameworks y lenguajes que uso: Visual Studio Code, Android Studio, Laravel, Astro, Flutter, Java, Kotlin, JavaScript, PHP, PL/SQL y SQL. |
| My titles | Mis titulaciones y cursos. |
| My projects | Mis proyectos, con un filtro por lenguaje (Java, PHP, Laravel, Kotlin y JavaScript). |

Además, un interruptor permite cambiar entre modo claro y oscuro.

## Proyectos

| Proyecto | Tecnologías | Descripción |
| :--- | :--- | :--- |
| [Shop for CS2](https://github.com/aleixSS-lab/tienda-cs2) | Laravel, PHP | Tienda online temática de Counter-Strike 2 para practicar el alta, la baja y la modificación de productos. |
| [DungeonQuest](https://github.com/aleixSS-lab/PROJECTE-Pro) | Java | Juego de mazmorras con personajes, enemigos y reglas propias, hecho en pareja como proyecto final de Programación. |
| [LladosFitnessBMICalculator](https://github.com/aleixSS-lab/LladosFitnessBMICalculator) | Kotlin | Primera app en Kotlin: una calculadora de IMC sencilla. |
| [ListaDeTuCompra](https://github.com/aleixSS-lab/ListaDeTuCompra) | Kotlin, Jetpack Compose, Firebase | App Android para hacer listas de la compra con categorías y etiquetas, que se pueden compartir por email y editar en tiempo real. |
| [Pasa la bomba](https://github.com/aleixSS-lab/Pasa-la-bomba) | JavaScript, Node.js, Socket.IO | Juego web multijugador de 2 a 8 jugadores: hay que pasarse la bomba antes de que explote; gana el último que queda en pie. |

## Estructura

```text
/
├── .github/workflows/static.yml   # publica la web en GitHub Pages
├── public/                        # favicon e imágenes
└── src/
    ├── components/                # secciones de la página
    │   ├── IconFrameworks/        # iconos de las tarjetas de proyectos
    │   ├── IconLenguages/
    │   ├── icons/                 # iconos de la sección "I code with"
    │   └── JavaScript/Filter.js   # filtro de proyectos por lenguaje
    ├── layouts/Layout.astro       # HTML base y variables del tema
    └── pages/index.astro          # página principal
```

## Cómo arrancarlo

Necesitas [Node.js](https://nodejs.org) 22.12 o superior.

| Comando | Qué hace |
| :--- | :--- |
| `npm install` | Instala las dependencias |
| `npm run dev` | Arranca el servidor de desarrollo en `localhost:4321/aleixs` |
| `npm run build` | Genera la web en `./dist/` |
| `npm run preview` | Sirve la web generada para revisarla |

## Añadir un proyecto

1. Añade una tarjeta `<div class="project" data-langs="...">` en `src/components/Projects.astro`, con título, descripción, `<ButtonGitHub href="..." />` y el icono del lenguaje.
2. En `data-langs` pon los lenguajes separados por espacios (`java`, `php`, `laravel`, `kotlin`, `javascript`). Si el lenguaje es nuevo, añade también su botón en el filtro.
3. Añade el proyecto a la tabla de este README.

## Publicación

Cada cambio que llega a la rama `master` se publica solo en GitHub Pages mediante el workflow `.github/workflows/static.yml`.
