# OCRIA

OCR gratuito en tu navegador, con doble lectura y verificación por código. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/ocria/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24832645.svg)](https://doi.org/10.5281/zenodo.24832645)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- Pasa a texto PDF escaneados y fotos (JPG, PNG, WEBP), con varias páginas (hasta 80 por PDF).
- Cada página la leen **dos motores por separado**: **A**, GLM-OCR (0,9B, licencia MIT; 94,6 en OmniDocBench v1.5 según su informe técnico, arXiv 2603.10910) dentro del navegador con Transformers.js 4.3.2 y WebGPU, o, como alternativa, la IA de la persona (OpenAI, Gemini o Claude) con su clave; y **B**, Tesseract 5 (Tesseract.js 7) dentro del navegador, que da cada palabra con su posición y su confianza.
- El código compara las dos lecturas palabra a palabra (subsecuencia común más larga) y clasifica cada diferencia: cifra distinta, palabra distinta, tilde, texto que solo leyó B (posible omisión de A), texto que solo leyó A (posible añadido), mismo texto en otro orden y ruido de Tesseract (estas dos últimas se ignoran).
- Cada página recibe un semáforo (rojo: cifras dudosas; ámbar: palabras dudosas; verde: las lecturas coinciden) y las diferencias se recuadran sobre la imagen.
- La persona decide cada diferencia (A, B o escribirla ella) y descarga Word editable, Markdown, PDF buscable (imagen + texto invisible con las posiciones de Tesseract), tablas en CSV para Excel y un informe de verificación en CSV. Todas las descargas se generan en el navegador, sin librerías ni conexión.
- Ejemplo de demostración sin clave ni descargas, en los tres idiomas: imagen ficticia, lectura B real de Tesseract y lectura A simulada con una cifra mal leída a propósito.

## Cómo se usa la IA

Por defecto no se usa ninguna IA externa: GLM-OCR y Tesseract se descargan una vez (unos 650 MB y unos 10 MB) desde Hugging Face y jsDelivr y quedan en la caché del navegador. Opcionalmente, el motor A puede ser la IA de la persona (OpenAI, Google Gemini o Anthropic Claude) con su propia clave, que se guarda solo en el navegador. No hace falta servidor.

## Privacidad

Los documentos, las lecturas y las decisiones se guardan solo en este navegador (IndexedDB). Con GLM-OCR y Tesseract nada sale del equipo. Si se elige «Tu IA», las imágenes de las páginas se envían al proveedor; las imágenes no se pueden enmascarar, así que antes del primer envío de la sesión se muestra un aviso con la instrucción que se enviará y se pide confirmación.

## Límites

- Dos lecturas que coinciden no garantizan que el texto sea correcto: si los dos motores se equivocan igual, no se detecta. Una página verde no está «certificada».
- Tesseract lee mal la letra manuscrita y las maquetas a varias columnas: en esos casos habrá más ámbar, y las diferencias de orden de lectura solo se reconocen cuando el mismo texto aparece en otro sitio.
- GLM-OCR se usa con la instrucción de página completa «Text Recognition:», sin el detector de maqueta de su SDK oficial: las tablas complejas pueden salir peor que en sus cifras publicadas.
- GLM-OCR necesita Chrome o Edge con WebGPU y unos 4 GB de memoria libre; sin WebGPU funciona por WebAssembly, muy despacio. En el móvil puede no caber.
- Lo que solo lee A no tiene posición en la imagen: se señala en la lista, no en la imagen. El PDF buscable usa las posiciones de Tesseract; si A leyó un texto que Tesseract no vio, no aparece en la capa invisible.
- Las cifras de las pruebas públicas las publican los autores de cada modelo.

## Pruebas

- `node tests/nucleo_test.js`: lógica de comparación, correcciones, tablas y PDF (14 pruebas).
- `NODE_MODULES=… python3 tests/ui_test.py`: navegador (Chromium) con Tesseract.js **real** servido desde `node_modules`, motor A simulado con errores plantados, IA en la nube simulada, CSP, descargas (Word, PDF, CSV), idiomas, móvil y persistencia.
- **No probado:** GLM-OCR real (el entorno de pruebas no tiene WebGPU ni acceso a Hugging Face) ni una clave real de IA.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).

Inspirada en la idea de MiniCPM-OCR Jev (OpenBMB): acompañar el OCR de un control que señale qué páginas necesitan revisión humana. Aquí ese control lo hace el código comparando dos lecturas independientes.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Borrás Rocher, F. (2026). *OCRIA* (v1.0.0) [Software]. https://fborrasumh.github.io/ocria/ DOI: [10.5281/zenodo.24832645](https://doi.org/10.5281/zenodo.24832645)

## Licencia

MIT. Véase [LICENSE](LICENSE).
