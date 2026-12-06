<p align="center">
  <img src="logo.png" alt="OpenWrapped" width="120" />
</p>

<h1 align="center">OpenWrapped</h1>

<p align="center">
  <strong>100% local, open-source Wrapped generator</strong> · <a href="#english">English</a> · <a href="#español">Español</a>
</p>

---

<a id="english"></a>

## English

**OpenWrapped** is a **100% client-side, MIT-licensed** web app that turns official data exports from platforms without a native Wrapped into a 7-slide visual recap and a downloadable `1080×1350` PNG poster.

Everything runs inside your browser using `FileReader` and `JSZip`. No files, histories, or stats ever leave your device.

### Supported platforms

Drop any official export on the home screen and OpenWrapped auto-detects the service:

| Platform | Supported files | What it analyzes |
| --- | --- | --- |
| **TikTok** | `.zip`, `.txt`, `.json` | Watch count, day streak, local peak hour, top searches, reposts, gifts & devices |
| **WhatsApp** | `.txt`, `.zip` (Android / iOS) | Total messages, top senders, most used words, shared links & peak hour |
| **Netflix** | `.csv`, `.zip` (GDPR) | TV series vs. movies, most watched titles & monthly pace |
| **Instagram** | `.zip`, `.json` (`liked_posts.json`) | Likes given, top liked accounts, saved posts & comments |
| **X / Twitter** | `.zip`, `tweets.js`, `like.js` | Posts, replies vs. originals, likes received & most replied-to accounts |
| **Letterboxd** | `.zip`, `diary.csv`, `watched.csv` | Films logged, average rating, 5-star picks & rewatches |

### Features

- **Zero-friction auto-detection:** drop any export file directly on the page.
- **Bilingual UI (ES / EN):** switches automatically to your browser language with a manual `ES / EN` toggle.
- **7-slide interactive Story:** navigate with clicks, arrow keys, or touch swipe on mobile.
- **Collectible PNG export (`1080×1350`):** renders a share-ready poster with an embedded chart, KPI grid, and profile archetype.

### Local use & deployment

1. Download the repository and open `index.html` in any modern browser.
2. Deploy for free:
   - **GitHub Pages:** push to your repo and enable **Settings → Pages → Deploy from a branch (`main`)**.
   - **Cloudflare Pages:** connect your repo (or upload the folder) for unlimited free bandwidth.

---

<a id="español"></a>

## Español

**OpenWrapped** es una aplicación web **100% local y de código abierto (MIT)** para generar resúmenes visuales (*Wrappeds*) de 7 tarjetas y un póster descargable en PNG (`1080×1350`) a partir de las exportaciones oficiales de plataformas que no ofrecen uno propio.

Todo el procesamiento ocurre dentro de tu navegador usando `FileReader` y `JSZip`. Ningún archivo, historial o estadística sale de tu dispositivo.

### Plataformas compatibles

Solo suelta tu archivo en la pantalla principal y OpenWrapped detecta automáticamente el servicio:

| Plataforma | Formatos soportados | Qué analiza |
| --- | --- | --- |
| **TikTok** | `.zip`, `.txt`, `.json` | Reproducciones, racha de días, hora pico local, búsquedas, reposts, regalos y dispositivos |
| **WhatsApp** | `.txt`, `.zip` (Android / iOS) | Mensajes totales, top participantes, palabras más usadas, enlaces y horario activo |
| **Netflix** | `.csv`, `.zip` (GDPR) | Series vs. películas, títulos más vistos y ritmo mensual |
| **Instagram** | `.zip`, `.json` (`liked_posts.json`) | Likes dados, cuentas favoritas, guardados y comentarios |
| **X / Twitter** | `.zip`, `tweets.js`, `like.js` | Posts, respuestas vs. originales, likes recibidos y cuentas frecuentes |
| **Letterboxd** | `.zip`, `diary.csv`, `watched.csv` | Películas vistas, nota media, 5 estrellas y rewatches |

### Funciones principales

- **Detección automática:** arrastra o selecciona tu archivo sin configurar nada previo.
- **Interfaz bilingüe (ES / EN):** detecta el idioma del navegador e incluye un selector rápido arriba a la derecha.
- **Historia interactiva en 7 tarjetas:** navega con clics, flechas del teclado o deslizando en móvil.
- **Exportación a foto PNG (`1080×1350`):** genera una tarjeta vertical lista para compartir con gráfica incluida.

### Uso local y despliegue

1. Descarga el repositorio y abre `index.html` directamente en cualquier navegador moderno.
2. Para publicarlo gratis en línea:
   - **GitHub Pages:** sube estos archivos a tu repositorio y activa **Settings → Pages → Deploy from a branch (`main`)**.
   - **Cloudflare Pages:** conecta el repositorio (o sube la carpeta) para obtener ancho de banda ilimitado.

---

## License / Licencia

MIT License — see [LICENSE](LICENSE).
