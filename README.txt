SHIFTMANAGER HTML 2.0

CONTENUTO
- index.html: applicazione
- manifest.webmanifest, sw.js, icon.svg: installazione PWA e cache offline

AVVIO
1. Aprire index.html in Chrome, Edge o Safari per l'uso locale.
2. Per installare la PWA e attivare la cache offline, pubblicare la cartella su un hosting HTTPS oppure avviare un server locale (es. python -m http.server 8000) e aprire http://localhost:8000.

DATI
I turni sono salvati nel localStorage del browser/dispositivo. Usare Backup regolarmente per esportare un file JSON.
L'importazione supporta JSON e CSV. Per file Excel .xlsx/.xls, esportare prima il foglio in CSV UTF-8.
Le festività nazionali italiane e il Lunedì dell'Angelo sono calcolati automaticamente.
Nota: la PWA richiede HTTPS o localhost; il semplice file:// non consente l'installazione PWA.
