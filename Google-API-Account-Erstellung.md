Damit der Bot auf die google API zugreifen kann, muss im File google-credentials.json ein gültiger Dienstkontoschlüssel mit Zugriff auf die text-to-speech API vorhanden sein.

1. Gratis account auf https://cloud.google.com/free  registrieren
(1 Mio Zeichen pro Monat sind Gratis)

## Anmeldedaten erstellen
1. Im Menü links: **APIs & Dienste -> Anmeldedaten** auswählen
2. Mit dem Button 'Anmeldedaten erstellen' ein **Dienstkontoschlüssel** erstellen.
3. Dienstkonto Name eintragen, Rolle **Projekt->Inhaber** auswählen, Schlüsseltyp: **JSON**
4. File als google-credentials.json speichern

## Text-to-speech API aktivieren
1. Im Menü links: **APIs & Dienste -> Dashboard** auswählen
2. mit dem Button '+ APIS und Dienste aktivieren' die Cloud Text-to-Speech API aktivieren
