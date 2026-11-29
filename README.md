<div align="center">

<img src="img/selloalianza.png" alt="Sello SOWOARS" width="120">

# SOWOARS · Plataforma Principal

**Creadores de proyectos innovadores.**
Transformamos ideas en realidades tecnológicas.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?logo=fontawesome&logoColor=white)

</div>

---

## Acerca del proyecto

`sowoars_program` es el sitio web principal de **SOWOARS**, una empresa dedicada a crear proyectos y microempresas tecnológicas. Presenta quiénes somos, las soluciones que hemos desarrollado y cómo contactarnos.

## Páginas

| Página | Archivo | Descripción |
| --- | --- | --- |
| Inicio | `index.html` | Presentación de la empresa, enfoque de trabajo y proceso en 4 pasos. |
| Creaciones | `asociacion.html` | Proyectos activos (Sistema POS, Cloudflare, POS Restaurantes, POS Labs) y microempresas asociadas. |
| Contacto | `contacto.html` | Ubicación, teléfono, correo, horario y accesos directos a WhatsApp y correo. |
| Inicio de sesión | `login.php` | Acceso de usuarios (se abre desde el menú de clic derecho). |

## Características

- Diseño **claro y responsive**, adaptado a computador, tablet y celular.
- **Menú móvil** desplegable y **menú contextual** personalizado al hacer clic derecho.
- Animaciones en el inicio (planeta Tierra, órbita y partículas), con respeto a la preferencia de **movimiento reducido** del sistema.
- **Accesibilidad:** enlace para saltar al contenido, foco visible con teclado, etiquetas `aria` y estructura semántica.
- Sombra dinámica en la cabecera al hacer scroll.
- Enlaces directos de llamada, correo y WhatsApp.

## Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
| --- | --- |
| **HTML5** | Estructura semántica de las páginas (`header`, `main`, `section`, `article`, `nav`, `footer`). |
| **CSS3** | Variables CSS, Flexbox, CSS Grid, degradados, `backdrop-filter`, animaciones (`@keyframes`), media queries y `clamp()` para tipografía fluida. |
| **JavaScript (vanilla)** | Menú móvil, menú contextual, sombra del header al hacer scroll y generación de partículas. Sin librerías externas. |
| **PHP** | Página de inicio de sesión (`login.php`). |
| **Font Awesome 6.4.0** | Iconos, cargados por CDN desde cdnjs. |
| **Wikimedia Commons** | Imagen de la Tierra (*Blue Marble*) usada en la portada. |

> No requiere compilación ni gestores de paquetes: es HTML, CSS y JavaScript puros.

## Estructura del proyecto

```text
sowoars_program/
├── index.html          # Inicio
├── asociacion.html     # Creaciones y microempresas
├── contacto.html       # Contacto
├── login.php           # Inicio de sesión
├── LÉAME.md            # Este archivo
└── img/
    ├── selloalianza.png   # Logo de la cabecera y el pie de página
    └── logo-pestana.png   # Icono de la pestaña (favicon)
```

## Paleta de colores

| Color | Hex | Uso |
| --- | --- | --- |
| Fondo | `#f5f7fc` | Fondo general |
| Fondo alterno | `#eaeefa` | Secciones destacadas |
| Texto | `#14183a` | Texto principal |
| Violeta | `#6d3ff0` | Color de acento |
| Turquesa | `#0891b2` | Color secundario |

El degradado de marca va de violeta a turquesa (`135deg`).

## Cómo ejecutarlo en local

1. Clona el repositorio:

   ```bash
   git clone https://github.com/<tu-usuario>/sowoars_program.git
   cd sowoars_program
   ```

2. Para ver las páginas estáticas, abre `index.html` en tu navegador.

3. Para probar también `login.php`, inicia un servidor local con PHP:

   ```bash
   php -S localhost:8000
   ```

   y entra a `http://localhost:8000`.

## Contacto

- **Ubicación:** Morales, Bolívar (Centro)
- **Teléfono / WhatsApp:** [311 721 9617](https://wa.me/573117219617)
- **Correo:** [todos1dia@gmail.com](mailto:todos1dia@gmail.com)
- **Horario:** todos los días

---

<div align="center">

&copy; 2026 SOWOARS. Creadores de proyectos innovadores.

</div>
