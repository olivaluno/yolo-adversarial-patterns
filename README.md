# YOLO im Browser: Personenerkennung ausprobieren

**Hier geht es zur Seite:** https://olivaluno.github.io/yolo-adversarial-patterns/

Klick auf den Link, erlaube den Zugriff auf die Kamera, wenn der Browser fragt, und probier es aus. Du brauchst nichts zu installieren und kein Konto.

## Was du damit machen kannst

- **Ein Foto hochladen:** Eine Datei auswählen, die erkannten Personen werden markiert.
- **Mehrere Fotos oder einen ganzen Ordner hochladen:** Die Bilder werden nacheinander ausgewertet, die Liste zeigt die Anzahl der Personen pro Bild.
- **Ein Webcam-Foto machen:** Ein Knopf nimmt das aktuelle Kamerabild auf und zählt die Personen.
- **Live-Video über die Webcam:** Die Erkennung läuft fortlaufend im Bild.

## Gut zu wissen

- **Alles läuft auf deinem Gerät.** Deine Fotos und dein Video werden nicht hochgeladen und nicht gespeichert. Wenn du den Tab schließt, ist alles weg.
- **Das Modell ist YOLOv8 nano.** Es erkennt ganze Personen, keine einzelnen Gesichter.
- **Das Live-Video ist auf dem Prozessor langsam.** Es schafft nur einige Bilder pro Sekunde. Das ist beabsichtigt, die Erkennung ist trotzdem gut zu sehen.
- **iPhone-Fotos im HEIC-Format** lassen sich im Browser oft nicht anzeigen. Exportiere sie als JPG oder PNG.
- **Erster Start:** Die Seite lädt das Modell (ca. 13 MB) und eine Bibliothek. Das dauert einen Moment.

## Für Browser-Experten

Die Seite besteht aus einer einzigen Datei, `index.html`, und dem Modell `yolov8n.onnx`. Die Erkennung läuft mit [ONNX Runtime Web](https://onnxruntime.ai/) direkt im Browser. Den gesamten Code kannst du im Browser ansehen, verändern und mit eigenen Bildern testen.
