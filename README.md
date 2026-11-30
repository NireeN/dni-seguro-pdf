# DNI Seguro · ID Safe Copy

[Español](#español) · [English](#english)

---

## Español

### Por qué existe esta herramienta

Es habitual que te pidan una copia de las dos caras del DNI: en un hotel, para alquilar una vivienda, al apuntarte a un gimnasio o al hacer un trámite. Si envías una foto en color, sin marcar y con todos los datos a la vista, alguien podría reutilizarla para hacerse pasar por ti. Muchas personas buscan una web que prepare la copia por ellas (juntar las dos caras, ocultar datos y marcarla), pero al usarla no sabes qué hacen con tus datos.

**DNI Seguro** hace todo ese proceso de forma local, en tu propio navegador, sin subir las fotos a ningún sitio:

- **Une las dos caras** en un folio A4.
- **Oculta los datos** que no haga falta enviar.
- **Añade una marca de agua**, un texto semitransparente sobre la copia que indica para quién es y para qué.
- **La convierte a blanco y negro**, si quieres.

Esta es una versión modificada de la herramienta original de Albert Puig / MiniTools (ver [Créditos](#créditos)).

### Uso

1. En esta página de GitHub, pulsa el botón verde **Code** y después **Download ZIP**.
2. Descomprime el archivo descargado. En Windows, haz clic derecho sobre él y elige **Extraer todo**.
3. En la carpeta extraída, haz doble clic en `index.html` (puede aparecer solo como `index`): se abrirá en tu navegador. No hay que instalar nada.
4. **Sube tus fotos** (JPG o PNG): arrastra el anverso y el reverso, o pulsa en cada zona. Con **Ajustar** puedes girar, enderezar y recortar cada foto.
5. **Tapa y marca:**
   - Elige **Tapar** y arrastra sobre los datos que quieras ocultar.
   - Con **Mover**, pulsa un rectángulo para moverlo, cambiar su tamaño o borrarlo.
   - En la marca de agua, escribe para quién es la copia, para qué y la fecha.
6. **Descarga** la copia: **Guardar PDF (A4)** para tener un documento (en la ventana de impresión, elige guardar como PDF), o **PNG** / **JPG** para tener una imagen.

> Antes de enviar la copia, abre el archivo descargado y comprueba que todo lo que querías ocultar está tapado.

### Funciones

- Anverso y reverso a tamaño de tarjeta sobre un folio A4.
- Giro, enderezado y recorte de cada foto.
- Rectángulos negros para ocultar información. Si cambias, ajustas o quitas una foto, sus rectángulos se borran.
- Marca de agua sobre cada tarjeta o sobre todo el folio, con aviso si está vacía o no la has personalizado.
- Blanco y negro opcional.
- Si una foto no se puede abrir (por ejemplo, un HEIC de iPhone en algunos navegadores), muestra un aviso y deja esa cara vacía.
- Descarga en PDF, PNG o JPG. En PNG y JPG puedes guardar el folio completo o solo las tarjetas.
- Las imágenes PNG y JPG no conservan los datos ocultos de las fotos originales, como la ubicación o el modelo del móvil.
- Botón **Quitar** en cada foto para borrar solo esa imagen y sus rectángulos.
- Botón **Borrar todo** para quitar las fotos y los rectángulos de una vez.
- En español e inglés. La pantalla se adapta al móvil, pero estas instrucciones son para ordenador.

### Privacidad y límites

- La página no envía ni guarda tus fotos, y no carga nada de internet. Además, está configurada para impedir que se conecte a otros sitios para enviar tus datos.
- Los únicos enlaces son los de los créditos: solo abren otra web si pulsas en ellos.
- Quitar o borrar una foto en la herramienta no elimina el archivo de tu equipo.
- La herramienta **no te protege** de las extensiones del navegador, de un equipo infectado ni de la copia automática en la nube de tus fotos o descargas.
- La marca de agua dificulta que reutilicen la copia, pero no lo impide.
- Antes de tapar un dato, comprueba que quien te pide la copia no lo exige.

### Créditos

- **Herramienta original:** [Albert Puig](https://github.com/mecsocse) / [MiniTools](https://getminitools.com/).
- **Aportaciones:**
  - [@otger](https://github.com/otger): marca de agua ajustada a cada tarjeta y descarga recortada.
  - [@superandoni](https://github.com/superandoni): [propuesta](https://github.com/Mecsocse/dni-seguro-pdf/pull/2) del aviso para fotos que no se pueden abrir.
- **Versión modificada:** [NireeN](https://github.com/NireeN), con la ayuda de [Claude](https://claude.com/claude-code) (Anthropic).

**Cambios de esta versión:** diseño más sencillo, más opciones para preparar las fotos y más protección de tu privacidad.

La [demo del proyecto original](https://mecsocse.github.io/dni-seguro-pdf/) no incluye estos cambios, y esta descripción no se aplica a ella.

### Licencia

Licencia MIT. Copyright (c) 2026 Albert Puig / MiniTools. Consulta el archivo [`LICENSE`](LICENSE).

---

## English

### Why this tool exists

You are often asked for a copy of both sides of your ID card or driver's license: at a hotel, to rent a home, when joining a gym or during paperwork. If you send a color photo, unmarked and with every detail visible, someone could reuse it to impersonate you. Many people look for a website to prepare the copy for them (joining both sides, hiding details and marking it), but when you use it you do not know what happens to your data.

**ID Safe Copy** does that whole process locally, in your own browser, without uploading your photos anywhere:

- **Puts both sides** on one A4 page.
- **Hides the details** you do not need to send.
- **Adds a watermark**, a semi-transparent text over the copy saying who it is for and why.
- **Converts it to grayscale**, if you want.

This is a modified version of the original tool by Albert Puig / MiniTools (see [Credits](#credits)).

### Usage

1. On this GitHub page, press the green **Code** button and then **Download ZIP**.
2. Unzip the downloaded file. On Windows, right-click it and choose **Extract All**.
3. In the extracted folder, double-click `index.html` (it may show just as `index`): it opens in your browser. Nothing to install.
4. **Add your photos** (JPG or PNG): drop the front and back, or click each area. Use **Adjust** to rotate, straighten and crop each photo.
5. **Redact and watermark:**
   - Choose **Redact** and drag over the details you want to hide.
   - With **Move**, tap a box to move it, resize it or delete it.
   - In the watermark, say who the copy is for, why, and the date.
6. **Download** the copy: **Save PDF (A4)** for a document (in the print window, choose to save as PDF), or **PNG** / **JPG** for an image.

> Before sending the copy, open the downloaded file and check that everything you meant to hide is covered.

### Features

- Front and back at card size on an A4 page.
- Rotate, straighten and crop each photo.
- Black boxes to hide information. If you change, adjust or remove a photo, its boxes are deleted.
- Watermark on each card or across the page, with a warning when it is empty or not personalized.
- Optional grayscale.
- If a photo cannot be opened (for example, an iPhone HEIC in some browsers), it shows a warning and leaves that side empty.
- Download as PDF, PNG or JPG. With PNG and JPG you can save the full page or the cards only.
- PNG and JPG images do not keep the hidden data of the original photos, such as location or phone model.
- **Remove** button on each photo to delete only that image and its boxes.
- **Delete all** button to remove the photos and boxes at once.
- English and Spanish. The screen adapts to mobile, but these instructions are for a computer.

### Privacy and limits

- The page does not send or store your photos, and loads nothing from the internet. It is also set up to stop it from connecting to other sites to send your data.
- The only links are in the credits: they open another website only if you click them.
- Removing or deleting a photo in the tool does not delete the file on your device.
- The tool **does not protect you** from browser extensions, an infected device, or automatic cloud backup of your photos or downloads.
- A watermark makes the copy harder to reuse, but does not prevent it.
- Before hiding a detail, check that whoever asks for the copy does not require it.

### Credits

- **Original tool:** [Albert Puig](https://github.com/mecsocse) / [MiniTools](https://getminitools.com/).
- **Contributions:**
  - [@otger](https://github.com/otger): card-fitted watermark and cropped download.
  - [@superandoni](https://github.com/superandoni): [proposal](https://github.com/Mecsocse/dni-seguro-pdf/pull/2) for the unreadable photo warning.
- **Modified version:** [NireeN](https://github.com/NireeN), with help from [Claude](https://claude.com/claude-code) (Anthropic).

**Changes in this version:** simpler design, more options to prepare your photos and stronger privacy protection.

The [original project's demo](https://mecsocse.github.io/dni-seguro-pdf/) does not include these changes, and this description does not apply to it.

### License

MIT License. Copyright (c) 2026 Albert Puig / MiniTools. See the [`LICENSE`](LICENSE) file.
