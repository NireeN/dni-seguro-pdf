# DNI Seguro · ID Safe Copy

> A single HTML file that puts both sides of an ID card on an A4 page, in grayscale, with a diagonal watermark and black redaction boxes. Your photos are processed inside your browser.

**This is a modified version by NireeN, with help from Claude,** of the original tool by **Albert Puig / MiniTools**. See [Credits](#credits--créditos).

[Español](#español) · [English](#english)

---

## Español

Une las dos caras del DNI/NIE en un folio A4, en blanco y negro, con una marca de agua diagonal y rectángulos negros sobre los datos que no haga falta enviar. Todo se procesa en tu navegador.

### Uso

1. Descarga la carpeta y abre `index.html` con doble clic. No hay que instalar nada.
2. **Sube tus fotos:** arrastra el anverso y el reverso, o pulsa en cada zona. Con **Ajustar** puedes girar, enderezar y recortar cada foto.
3. **Tapa y marca:**
   - Elige **Tapar** y arrastra sobre lo que no necesiten.
   - Con **Mover**, pulsa un rectángulo para arrastrarlo, cambiar su tamaño o borrarlo.
   - Escribe en la marca de agua para quién es la copia y para qué, y la fecha.
4. **Descarga:** **Guardar PDF (A4)**, o bien PNG o JPG (folio completo o solo las tarjetas).
5. Pulsa **Borrar todo** al terminar.

Antes de enviar la copia, abre el archivo y revisa que todo lo que querías tapar está tapado.

### Funciones

- Anverso y reverso a escala de tarjeta ID-1 (85,6 × 54 mm) sobre A4 (`1240 × 1754 px`).
- Blanco y negro opcional.
- Marca de agua dentro de cada tarjeta o en todo el folio, con aviso si está vacía o es la genérica.
- Rectángulos negros que sustituyen los píxeles de la imagen exportada, con **Deshacer** y **Limpiar**.
- Al cambiar, ajustar o quitar una foto se borran sus rectángulos.
- Los PNG y JPG se generan de nuevo, sin los datos EXIF (ubicación, modelo del móvil) de las fotos originales.
- El PDF se imprime sin encabezados ni pies del navegador.
- Interfaz en español e inglés, para escritorio y móvil.

### Privacidad y límites

- La página no incluye código que envíe o guarde tus fotos, no carga recursos externos. Sus únicos enlaces son los de los créditos, que solo abren otra web si pulsas en ellos. Una política de seguridad (CSP) impide además que cargue recursos de fuera o haga peticiones de datos.
- Eso **no protege** de extensiones del navegador, de un equipo comprometido ni de la sincronización en la nube de tus fotos o de la carpeta de descargas.
- La marca de agua dificulta la reutilización de la copia, pero no la impide.
- Cada organización decide qué copia acepta: comprueba qué datos necesitan antes de taparlos.
- Si vuelves a descargar o modificas `index.html`, revísalo de nuevo.

---

## English

Combines both sides of an ID card or driver's license on an A4 page, in grayscale, with a diagonal watermark and black boxes over the data you do not need to send. Everything is processed in your browser.

### Usage

1. Download the folder and double-click `index.html`. Nothing to install.
2. **Add your photos:** drop the front and back, or click each area. Use **Adjust** to rotate, straighten and crop each photo.
3. **Redact and watermark:**
   - Choose **Redact** and drag over anything they do not need.
   - With **Move**, tap a box to drag it, resize it or delete it.
   - Say in the watermark who the copy is for and why, and the date.
4. **Download:** **Save PDF (A4)**, or PNG / JPG (full page or cards only).
5. Press **Delete all** when you are done.

Before sending the copy, open the file and check that everything you meant to hide is hidden.

### Features

- Front and back at ID-1 card scale (85.6 × 54 mm) on A4 (`1240 × 1754 px`).
- Optional grayscale.
- Watermark inside each card or across the page, with a warning when it is empty or generic.
- Black boxes that replace the pixels of the exported image, with **Undo** and **Clear**.
- Changing, adjusting or removing a photo deletes its boxes.
- PNG and JPG files are generated anew, without the EXIF data (location, phone model) of the original photos.
- The PDF prints without browser headers or footers.
- English and Spanish interface, for desktop and mobile.

### Privacy and limits

- The page has no code that sends or stores your photos, loads no external resources. Its only links are in the credits, and they open another website only if you click them. A Content Security Policy also stops it from loading outside resources or making data requests.
- That does **not** protect you from browser extensions, a compromised device, or cloud sync of your photos or downloads folder.
- A watermark makes a copy harder to reuse, but does not prevent it.
- Each organization decides which copies it accepts: check what they need before redacting.
- If you download `index.html` again or modify it, review it again.

---

## Credits · Créditos

- **Creador original / Original author:** **[Albert Puig](https://github.com/mecsocse) / [MiniTools](https://getminitools.com/)**. Idea y versión original de la herramienta · Idea and original tool.
- **Contribución / Contribution:** [@otger](https://github.com/otger) — marca de agua ajustada a cada tarjeta y exportación recortada · card-fitted watermark and cropped export.
- **Versión modificada / Modified version:** **[NireeN](https://github.com/NireeN)**, con la ayuda de [Claude](https://claude.com/claude-code) (Anthropic) · with help from [Claude](https://claude.com/claude-code) (Anthropic).
- **Versión original / Original version:** [demo en GitHub Pages](https://mecsocse.github.io/dni-seguro-pdf/). No incluye los cambios de esta versión y lo indicado en este documento no se aplica a ella · It does not include the changes in this version, and this document does not describe it.

### Cambios de esta versión · Changes in this version

- Política de seguridad y eliminación de los enlaces externos de la página · Content Security Policy and removal of in-page external links.
- Nueva interfaz en tres pasos · New three-step interface.
- Girar, enderezar y recortar · Rotate, straighten and crop.
- Edición de los rectángulos negros; se elimina el pixelado · Editable black boxes; pixelation removed.
- Exportación JPG y borrado de todo · JPG export and delete all.
- PDF sin encabezados del navegador y corrección del idioma de la marca de agua · PDF without browser headers and watermark language fix.

---

## License · Licencia

MIT License — Copyright (c) 2026 Albert Puig / MiniTools. See [`LICENSE`](LICENSE).
