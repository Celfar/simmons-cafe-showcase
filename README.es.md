[Read in English](README.md)

# Simmons Café

Sitio de Simmons Café, cafetería y tostaduría de especialidad de Resistencia, Argentina: un catálogo de cafés con pedidos online y el Club Simmons, un programa de fidelidad con puntos, premios y una pantalla para los baristas. En vivo en https://simmonscafe.com.ar.

> Esto es una vitrina. El código es privado porque es un trabajo comercial para un cliente. Podemos mostrarlo en una llamada.

## Capturas

| | |
|---|---|
| ![Inicio en computadora](screenshots/01-home-desktop.png) | ![Club Simmons](screenshots/02-club-desktop.png) |
| Inicio: el logo se dibuja solo y después aparecen tres opciones. | Club Simmons, antes de entrar con Google. |
| ![Catálogo de cafés](screenshots/03-catalog-desktop.png) | ![Inicio en el celular](screenshots/04-home-mobile.png) |
| Catálogo de cafés. | Inicio en el celular. |
| ![Club en el celular](screenshots/05-club-mobile.png) | ![Un café del catálogo](screenshots/06-coffee-card-mobile.png) |
| Página del Club en el celular: premios, promociones para socios y cómo funcionan los puntos. | Un café: origen, variedad, altura, tostador y notas. |
| ![Carrito del pedido](screenshots/07-order-cart-mobile.png) | |
| Carrito y formulario del pedido. | |

Solo capturas del sitio público. El panel del dueño y la pantalla del barista muestran datos de socios y no se incluyen.

## El problema

Simmons tuesta y vende café en grano para llevar a casa en Resistencia y Corrientes. Necesitaba un lugar donde la gente vea qué cafés hay hoy y deje un pedido completo, sin una tienda online entera ni cobro online. Después quiso premiar a los clientes habituales, en el local y en la web, con puntos que el personal carga en pocos segundos en el mostrador.

## Qué hace

**Catálogo de cafés**
- Cafés con foto, origen, variedad, altura, tostador y notas. Por cuarto o por kilo, en grano o molido para el método de preparación que se elija.
- Descuentos por cantidad (combos) que arma el dueño.
- Cada café tiene su propio enlace y su QR, con vista previa al compartirlo por WhatsApp. Si se le cambia el nombre, los enlaces viejos siguen andando.
- El pedido se guarda con número, se descuenta el stock y al local le llega un WhatsApp por la WhatsApp Cloud API de Meta. El pago y la entrega se coordinan por WhatsApp; el sitio no cobra.

**Club Simmons**
- Entrada con Google. Puntos por cada compra, en el local o en la web, y premios para canjear.
- Un café de bienvenida para retirar dentro de los cinco días hábiles. El dueño marca los feriados en que el local cierra, y esos no cuentan.
- Promociones para socios según el día de la semana.
- El socio puede borrar su cuenta desde su propia página.

**Pantalla del barista**
- Busca al socio por teléfono, carga el monto del ticket, suma puntos y canjea premios.
- Topes por compra y por día. Tocar dos veces carga una sola vez. Un error se anula dentro de un plazo corto.
- Desde diciembre de 2026 el sistema de caja de la cafetería suma los puntos junto con la venta, por una conexión privada entre los dos sistemas.

**Panel del dueño**
- Pedidos, productos, métodos de molienda, combos y textos del sitio, todo editable sin tocar código. Las fotos se achican solas al subirlas.
- Configuración del Club, premios, baristas, socios con filtros por cumpleaños y cupón, y el historial de cada movimiento de puntos.

**Páginas legales** de términos, privacidad, cookies, términos de compra, botón de arrepentimiento, soporte y bases del Club.

## Cómo está hecho

- Cloudflare Pages para el sitio, Pages Functions para la API y D1 (SQLite) para pedidos, catálogo, socios y puntos.
- Módulos de JavaScript sin framework y sin paso de build. Política de seguridad de contenido estricta: ni un script ni un estilo en línea en todo el sitio.
- Tests con `node --test` y una compuerta de calidad antes de cada publicación.

Decisiones que se pueden contar:

- **El precio lo pone el servidor.** El navegador solo manda id del café, presentación, cantidad y molienda. El servidor busca el precio en la base y calcula el total y el descuento del combo, así que tocar el carrito en el navegador no cambia nada.
- **El pedido se guarda antes del WhatsApp.** Si falla la API de Meta, el pedido igual queda en el panel.
- **Los puntos solo se mueven del lado del local:** un barista con sesión, el panel del dueño, la caja de la cafetería o un pedido web entregado. Cada carga lleva una referencia única, así un doble toque o un reintento no suma dos veces. Un socio nunca puede sumarse puntos a sí mismo.
- **Los puntos vencen a los 12 meses sin actividad, y se calcula al leer.** No hace falta una tarea programada y nada puede quedar atrasado.
- **El catálogo vive en la base.** El dueño cambia precios, stock y textos desde el panel; no hay una segunda copia de la lista de precios en la página.

## También para el mismo equipo: Mejor Café NEA 2026

Una página y un formulario de preinscripción para Mejor Café NEA 2026, una competencia regional de baristas que se hizo en Corrientes. Mismo stack (Cloudflare Pages y D1): el mail es único a nivel de base de datos, un campo oculto frena a los bots simples, la organización revisa las inscripciones en un panel con clave, y hay avisos opcionales por WhatsApp y por mail. Las inscripciones cerraron el 4 de septiembre de 2026, con los cupos completos; el formulario muestra ahora un aviso de cierre y el servidor rechaza inscripciones nuevas.

## Estado

El catálogo está online desde septiembre de 2026, con dominio propio desde octubre de 2026. El Club Simmons está en vivo desde noviembre de 2026, con versiones que se publican a medida que el local pide cambios. 63 commits desde que el proyecto pasó a git a fines de octubre de 2026 y unos 760 tests automáticos.

## Contacto

Hecho por Celfar, Resistencia, Argentina. https://celfar.com.ar
