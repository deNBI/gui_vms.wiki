Hallo,

Hier sind nun die ersten Anleitungen zum Installieren von Weiterleitungenssoftwaer fuer graphische Oberflaechen auf einer Ubuntu-VM.

## Vorbereitung:
Es muss ebenfalls eine Graphische Oberflaeche mitinstalliert werden. Wir verwenden hier XFCE, dies kann jedoch auch durch z.B. Gnome ersetzt werden. 
> sudo apt install xfce4

## X2Go:

### Server:
Zunaechst muss Ubuntu das X2Go-Repository bekannt sein:
> sudo add-apt-repository ppa:x2go/stable
> sudo apt-get update

Anschließend kann der Server Installiert werden:
> sudo apt-get install x2goserver x2goserver-xsession

### Client:
Dieser muss von der X2Go-Webseite heruntergeladen werden: 
> https://wiki.x2go.org/doku.php/doc:installation:x2goclient

Nach der Installation muss der Client gestartet werden:
* Sitzung->Neue Sitzung
* Host-Adresse eintragen, sowie ubuntu als Login und den RSA-/DSA-Schluessel angeben
* mit ok bestaetigen und rechts auf die Sitzung klicken
* fertig

## Tiger-VNC
Es wird gerade nach einer vereinfachten Variante geschaut; Die Anleitung folgt in kuerze


