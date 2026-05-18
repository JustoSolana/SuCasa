WEB FINAL - SU CASA RESTAURANTE

Archivos principales:
- index.html: página web principal.
- assets/logo-su-casa.jpg: logo.
- assets/carta-2026.pdf: carta en PDF.
- assets/carta-pages/: carta convertida a imágenes para que se vea bien en celular.
- assets/fotos/: fotos reales enviadas por Su Casa. La web usa solamente estas fotos.

FOTOS INCLUIDAS Y USO SUGERIDO:
- salon-principal.jpg: foto principal del inicio/hero.
- patio-salon.jpg: sección Nosotros.
- ravioles-crema-nueces.jpg: tarjeta Pastas caseras.
- matambre-roquefort.jpg: tarjeta Carnes.
- milanesa-tortilla.jpg: tarjeta Minutas.
- pasta-gratinada.jpg: tarjeta Entradas / plato de pasta.
- brownie-helado.jpg: tarjeta Postres.
- bodega-vinos.jpg: tarjeta Vinos y bebidas.
- fachada-cartel.jpg: galería y ubicación.
- gnocchi-caseros.jpg: galería.
- milanesa-champignon.jpg: galería.

CÓMO CAMBIAR LA FOTO PRINCIPAL:
1) Abrí index.html.
2) Buscá: .hero {
3) Dentro vas a ver: url('assets/fotos/salon-principal.jpg')
4) Cambiá ese nombre por otra foto de assets/fotos.
Ejemplo:
url('assets/fotos/fachada-cartel.jpg')

CÓMO CAMBIAR UNA FOTO DE UNA TARJETA:
1) Abrí index.html.
2) Buscá el nombre de la tarjeta, por ejemplo: Pastas caseras.
3) Arriba vas a ver una línea como:
<img src="assets/fotos/ravioles-crema-nueces.jpg" alt="..." />
4) Cambiá el archivo por otra foto de assets/fotos.

IMPORTANTE:
Para no mostrar imágenes que no sean del restaurante, NO uses links de internet para fotos.
Usá solamente archivos dentro de assets/fotos.

CÓMO CAMBIAR EL PDF DE LA CARTA:
1) Reemplazá el archivo assets/carta-2026.pdf por el PDF nuevo.
2) Si querés que también se vea página por página como imagen, hay que convertir el PDF a imágenes y reemplazar assets/carta-pages/page-1.png, page-2.png, etc.

CÓMO ABRIR LA WEB EN TU COMPUTADORA:
1) Abrí la carpeta sucasa_site.
2) Hacé doble clic en index.html.

CÓMO SUBIRLA PARA QUE SEA PÚBLICA EN NETLIFY:
1) Entrá a https://www.netlify.com/
2) Creá una cuenta o iniciá sesión.
3) Andá a Add new project.
4) Elegí Deploy manually.
5) Arrastrá la carpeta completa sucasa_site.
6) Esperá unos segundos.
7) Netlify te da un link público para compartir.

No subas solo el index.html. Tenés que subir la carpeta completa porque ahí están el logo, las fotos, el PDF y las páginas de la carta.
