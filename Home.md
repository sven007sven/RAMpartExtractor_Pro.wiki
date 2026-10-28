# 🏛️ Willkommen im RAMpartExtractor Pro Wiki

Dieses Wiki dokumentiert die technische Architektur, die Sicherheitsphilosophie und die Bedienung des **RAMpartExtractor Pro by Sven Nahrstedt**. 

Hier erfährst du im Detail, wie das Tool deine Hardware schützt und warum die In-Memory-Isolierung der herkömmlichen Festplatten-Extraktion meilenweit überlegen ist.

---

## 💡 Die Kernidee: Warum RAMpartExtractor?

Klassische Archivierungsprogramme belasten deine SSD und gefährden dein System. Jedes Mal, wenn ein Archiv geöffnet wird, extrahieren Programme wie WinRAR die Dateien ungeprüft in den temporären Windows-Ordner (`AppData\Local\Temp`). 

Das bedeutet:
1. **Malware berührt deine SSD:** Schadcode ist physisch auf der Festplatte vorhanden, noch bevor ein Antiviren-Scanner die Datei blockieren kann.
2. **SSD-Verschleiß:** Das ständige Schreiben und Löschen von potenziell infizierten oder temporären Dateien verringert die Lebensdauer (Schreibzyklen) moderner Solid-State-Drives.

### 🛡️ Das RAMpart-Prinzip: Erst isolieren, dann berühren!

Der RAMpartExtractor Pro fängt das Archiv direkt im **Arbeitsspeicher (RAM)** ab. Über einen virtuellen In-Memory-Stream (`io.BytesIO`) wird die Dateistruktur im flüchtigen Speicher gescannt und analysiert. **Die Festplatte bleibt absolut unberührt**, bis alle Sicherheits-Schilde (YARA-Signaturen, Whitelists, ZIP-Bomben-Defuser) ein fehlerfreies, grünes Signal geben.

---

## 📸 Das Interface (GUI) im Überblick

Das Tool verfügt über eine moderne, hardware-nahe Dark-Mode-Oberfläche, die im Gaming- und Power-User-Setup eine hervorragende Figur macht.

### Hauptfenster & Manuelle Extraktion
Hier kannst du jedes beliebige ZIP-, RAR- oder 7z-Archiv manuell auswählen, einen Zielordner definieren und den sicheren In-Memory-Prozess per Knopf starten. Im Echtzeit-Protokoll siehst du genau, welche Sicherheits-Schilde gerade aktiv sind.

> 📍 **<img width="702" height="582" alt="grafik" src="https://github.com/user-attachments/assets/b56327b0-6791-49ec-888b-deb21614d687" />**
> *Beispiel: [Screenshot der Haupt-Oberfläche nach dem Start]*

---

## 🛑 Schilde im Einsatz: Bedrohungsabwehr

Wenn das Tool im RAM eine Bedrohung (z. B. eine verbotene Dateiendung, eine ZIP-Bombe oder ein YARA-Schadcodemuster) erkennt, wird das Schreiben auf die Festplatte blockiert und Windows schlägt nativen Systemalarm.

### Windows System-Push-Benachrichtigung bei Alarm:
Das Tool nutzt das Windows-Info-Center, um dich in Echtzeit über abgefangene Downloads oder blockierte Bedrohungen zu informieren.

> 📍 <img width="699" height="746" alt="grafik" src="https://github.com/user-attachments/assets/f3efe8e2-155c-4fe6-8a57-bd209de37bd6" />
> *Beispiel: [Screenshot der Windows-Benachrichtigung am Bildschirmrand]*

---

## ⚙️ So nutzt du den Auto-Download-Wächter

Der integrierte **Download-Watcher** läuft hocheffizient als Hintergrund-Thread. 

1. Lade eine Archivdatei im Browser herunter.
2. RAMpartExtractor Pro erkennt die Datei im `Downloads`-Ordner in Millisekunden.
3. Die GUI öffnet sich, lädt die Datei automatisch in den Quarantäne-RAM und bereitet den sicheren Pfad vor.

---

*RAMpartExtractor Pro – Weil deine Hardware kein Testgelände für Schadcode ist.*  
**Projekt geleitet und entwickelt von Sven Nahrstedt.**
