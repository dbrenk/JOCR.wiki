dab 30.06.2015

HOWTO:
you have to give me 3 parameters: mode (-OCR/-READ/-AUTO), infile (PDF/TIF/BMP/PNG) and outfile (TXT)";

- OCR  : using tesseract for character recognition
- READ : using pdfbox to extract text from "text-based" PDF files
- AUTO : tries to extract text with pdfbox and fallback to tesseract if it is not a text-based PDF file