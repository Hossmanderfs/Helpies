# The Helpies: ¡Alegría a domicilio!

Sitio web de **The Helpies**, la serie animada de Bakedbear Productions. Es HTML y CSS puro: no hay que instalar nada, basta con abrir `index.html` en el navegador.

## Páginas

| Archivo | Qué muestra |
|---|---|
| `index.html` | Sobre Helpies (página de inicio) |
| `personajes.html` | Fichas de los Helpies y de la administración de SMILE; se voltean al pasar el mouse |
| `capitulos.html` | Las dos series: Helpies y MiniHelpies |
| `capitulos_helpies.html` / `capitulos_minihelpies.html` | Lista de capítulos de cada serie |
| `helpies-piloto.html` / `minihelpies-piloto.html` | Página de cada capítulo (con su video) |
| `material_extra.html` | Cómics, con visor y zoom |
| `redes_sociales.html` | Instagram y Spotify |
| `styles.css` | Todos los estilos del sitio |

## Carpetas e imágenes

- `Comics/`: los cómics originales en PNG.
- `Comics/web/`: versiones livianas para la página (`nombre.webp`, unos 1400 px) y para el visor (`nombre-grande.webp`, 2048 px).
- `icono-*.webp`: caritas redondas que salen atrás de cada ficha.
- `Reggie.png`, `Rei.png`, `Jane.png`, `Julieth.png`, …: dibujos de los personajes.

## Cómo agregar contenido

Cada archivo tiene comentarios en el lugar exacto donde se edita. En resumen:

- **Un capítulo nuevo:** copia `helpies-piloto.html` con otro nombre y pega el video de YouTube donde dice el comentario. En la lista de capítulos, cambia el `Próximamente` del ticket por `<a class="btn" href="nuevo-archivo.html">Ver capítulo</a>` y quítale `ticket-pronto` a la clase.
- **Un cómic nuevo:** guarda sus dos versiones en `Comics/web/` y copia un `<article class="comic">` en `material_extra.html`. Se acomoda solo en filas de a 2.
- **Un personaje nuevo:** copia un `<article class="personaje">` completo en `personajes.html` y cambia el dibujo, el color (`--color`), el ícono y los textos.

## Publicarlo con GitHub Pages

1. En GitHub Desktop: **File > Add local repository**, elige esta carpeta y acepta crear el repositorio.
2. Haz el primer commit y luego **Publish repository**. Si quieres que la página sea pública, desmarca *Keep this code private*.
3. En GitHub, en el repositorio: **Settings > Pages > Branch: main / (root) > Save**.
4. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

GitHub distingue mayúsculas de minúsculas en los nombres de archivo: `Reggie.png` y `reggie.png` son archivos distintos. Si una imagen se ve en tu computador pero no en internet, revisa eso primero.

---

© 2026 Helpíes. Todos los derechos reservados. Bakedbear Productions.
