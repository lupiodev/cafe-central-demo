# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

Página web de Café Central para clientes del barrio, que casi siempre la abren desde el celular. Es un solo archivo, `index.html`, con el HTML y el CSS juntos. No tiene JavaScript, dependencias, build ni servidor. Se abre con doble clic y debe seguir así: nada que haya que instalar y nada que dependa de internet para verse bien (por eso usa fuentes del sistema).

## Marca

- Nombre: Café Central.
- Colores cálidos.
- Tono cercano.

## Siempre

- Precios en dólares con dos decimales (por ejemplo, `$3.75`).
- Todo en español.

## Nunca

- No cambies el menú (productos o precios) sin preguntar antes.
- No agregues datos personales de clientes.

## Reglas del proyecto

- **`menú.txt` es la fuente de los precios.** La lista `.menu` de `index.html` debe tener los mismos productos y precios. Si cambias un precio, cámbialo en los dos archivos y confirma con:
  ```bash
  grep -n "\$[0-9]" menú.txt index.html
  ```
- **Datos de ejemplo:** el número de WhatsApp y teléfono, el correo de cotizaciones, la dirección (también en el enlace del mapa), el horario y el mínimo de personas de los paquetes de oficina son inventados. Cada uno está marcado con un comentario `<!-- PENDIENTE: ... -->`. Para verlos:
  ```bash
  grep -n PENDIENTE index.html
  ```
  El número aparece en dos enlaces (`wa.me` y `tel:`).
- **Contacto y cotización sin servidor:** el pedido va por un enlace `wa.me` con el mensaje ya escrito, y por `tel:`. La cotización de desayunos para oficinas es un `mailto:` con el asunto "Cotización de desayunos" y una guía en el cuerpo. El dueño pidió que no haya formulario.

## Estructura de index.html

- Colores en variables de `:root`: tonos cálidos café y terracota. `--acento` y `--acento-oscuro` son el color de los botones y de los títulos.
- Barra de navegación fija arriba (`nav`), con enlaces a secciones por `id`: `inicio`, `menu`, `oficinas`, `horario`, `ubicacion`, `contacto`. En pantallas de 480 px o menos la barra usa letra más chica para que las seis secciones quepan en una línea. Si agregas una sección, revisa que la barra siga en una sola línea a 375 px.
- Componentes que se reutilizan: `.tarjeta` (caja blanca), `.boton` (botón en forma de píldora; el del encabezado es blanco) y `.acciones` (fila de botones). Los paquetes de oficina usan `.paquetes`, un grid de 1 columna que pasa a 3 a partir de 700 px.

## Cómo revisar cambios

Abre `index.html` en el panel del navegador a 375×812 (preset móvil). Revisa que no haya que moverse de lado (`document.documentElement.scrollWidth === clientWidth`), que la barra quede en una línea y que los precios coincidan con `menú.txt`. Para los enlaces de contacto, lee el `href` en vez de abrirlos.
