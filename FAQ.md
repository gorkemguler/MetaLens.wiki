[Türkçe](SSS)

### Does MetaLens upload my files anywhere?
No. All parsing happens inside your browser. The only network request is downloading the file you are inspecting from the site it is already on. Files you drop into the viewer never leave your computer.

### Why does a photo from Instagram / X / WhatsApp show no location?
These platforms strip EXIF data when an image is uploaded, so there is nothing left to read. That is expected, not a bug. Original files (email attachments, cloud drives, personal websites, PDFs and Office documents) usually keep their metadata.

### The panel does not appear on a tab.
The panel only appears when the tab shows a file directly (an image, PDF, video or audio URL), not on normal web pages. For a normal page, use the popup's page scan. Also check that "Auto panel" is on in the popup.

### A site returns "HTTP 403".
Some sites block downloads that do not come from their own pages. MetaLens retries once in the background with the source page as Referer. If that also fails, save the file and drop it into the viewer.

### Why can't this PDF / Office file be read?
PDFs that need a password to open and password-protected Office files are encrypted; MetaLens only shows their encryption details. PDFs that open without a password but restrict printing or copying are decrypted and fully analyzed.

### Which files can be cleaned?
JPEG, PNG, WebP, GIF, SVG, PDF, DOCX/XLSX/PPTX, ODT/ODS/ODP, MP4/MOV/M4A, HEIC/AVIF, MP3, FLAC and WAV. Encrypted PDFs, MKV, OGG, AVI and legacy DOC/XLS/PPT files are analyzed but not cleaned. The result always lists anything that was left behind.

### Is a cleaned PDF completely clean?
The document info and XMP metadata are removed. Images placed inside the PDF may still carry their own EXIF, and older revisions of an edited PDF may remain in the file; both are pointed out in the result. For maximum safety, print the PDF to a new PDF before sharing.

### How large can a file be?
Up to 512 MB. For large PDFs, videos and photos only the parts that hold metadata are downloaded when the server supports HTTP Range requests.

---

Back to: [Home](Home) · [Feature Tour](Feature-Tour)
