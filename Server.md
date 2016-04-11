## Bomberman-Server
Der Server wird in Go (1.6) entwickelt. Daher muss zuerst Go installiert werden um den Server ausführen zu können.
  
[Go installieren](https://golang.org/doc/install)  
  
Nachdem Go installiert und der GOPATH gesetzt wurde muss man im Go-Workspace einen Ordner "src" erstellen und kann dort den Bomberman-Server hineinclonen.  

Beispiel-Workspace:  
```text
$ echo $GOPATH
```
```text
~/go/
```

$GOPATH/src/bomberman-server (bomberman-server-directory)  
 
1. Anwendung bauen: $ go install <bomberman-server-directory>
2. Server starten: in $HOME/go/bin/bomberman-server

Per Telnet auf Port 5000 verbinden.