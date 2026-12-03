# Tejiditos · Tienda con precios aproximados

Esta versión parte de la última revisión de diseño y tipografía, manteniendo fotografías, logotipo, páginas y animaciones.

## Abrir y publicar

1. Abre `index.html` en el navegador o usa Live Server en Visual Studio Code.
2. Para GitHub Pages, sube **el contenido de esta carpeta** a la raíz del repositorio (junto a `index.html`), no la carpeta contenedora.
3. No hay instaladores, servidor ni pasarela de pago. El botón del carrito envía un mensaje al WhatsApp comercial.

## Precios de referencia (COP)

- Llavero de fresita: $15.000
- Héroe tejido: $45.000
- Amigurumi Appa: $70.000
- Vaquita adorable: $30.000
- Ramo de tulipanes tejidos: $49.000
- Mini fresitas tejidas: $18.000
- Llavero de ranita: $15.000
- Pollito amarillo: $18.000
- Llavero de corazón lila: $15.000
- Muñequito rojo: $38.000
- Gatito de ojitos dorados: $27.000
- Pulpito lila: $22.000
- Ramo de girasol: $49.000
- Conjunto turquesa: $95.000
- Tops tejidos de colores: $48.000
- Conjunto turquesa · detalle: $95.000

Son cifras **estimadas** definidas para la maqueta a solicitud de la marca. Se debe verificar el precio final con Tejiditos antes del cobro. El ramo se muestra a un precio de conjunto, no a $7.000 por ramo; el precio de $7.000 fue la referencia aproximada por flor y la presentación puede variar. Las dos fotografías del conjunto turquesa siguen como dos tarjetas de demostración del **mismo conjunto**: no deben interpretarse como dos prendas distintas.

## Para cambiar los precios

Edita el objeto `PRICE_LIST` al comienzo de `app.js`. Los números están expresados en pesos colombianos sin separadores, por ejemplo `15000`. También puedes actualizar el listado informativo `assets/productos.json`. El sitio muestra precios desde `app.js`.

## Funcionamiento

- El carrito calcula subtotales y total estimado según cantidades, los muestra en COP y los incorpora al texto del mensaje de WhatsApp.
- Los favoritos y el carrito se conservan en este navegador mediante `localStorage`.
- Se aceptan pedidos solo para entregas locales en Moniquirá. Métodos de pago comunicados: Nequi, Daviplata, Nu y llave.
- Las imágenes son suministradas por la marca.
