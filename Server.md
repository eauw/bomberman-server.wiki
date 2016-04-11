## Bomberman-Server
Der Server wird in Go (1.6) entwickelt. Daher muss zuerst Go installiert werden um den Server ausführen zu können.
  
[Go installieren](https://golang.org/doc/install)  
  
Nachdem Go installiert und der GOPATH gesetzt wurde muss man im Go-Workspace einen Ordner "src" erstellen und kann dort den Bomberman-Server hineinklonen.  

Beispiel-Workspace:  
GOPATH ausgeben lassen:  
```text
$ echo $GOPATH
```
```text
~/go/
```

$GOPATH/src/bomberman-server (bomberman-server-directory)  
 
Anwendung bauen:  
```text
$ go install <bomberman-server-directory>
```
Server starten:  
```text
$ $GOPATH/bin/bomberman-server
```

Per Telnet auf Port 5000 verbinden.