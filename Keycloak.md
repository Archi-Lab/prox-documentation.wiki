Keycloak ist eine OpenSource Lösung zur Benutzer- und Rechteverwaltung. Keycloak wird als eigener Microservice ausgeführt und bietet die Möglichkeit des Single Sign On. Dabei müssen sich Benutzer nur auf einer Webseite (Prox oder Coalbase) einloggen und sind dann automatisch auf der Anderen auch eingeloggt.   
In diesem Projekt wird Keycloak verwendet, um sicherzustellen, dass nur berechtigte Personen Projekte in Prox bearbeiten können.

# Funktion
Das folgende Diagramm zeigt den Ablauf bei der Anmeldung und dem bearbeiten eines Projektes.

![Keycloak](images/prox_keycloak_flow.jpg)
   
Zu Beginn klickt der Benutzer auf den Login Button im Menü von Prox. Der Login-Prozess wird nicht vom Frontend selbst durchgeführt, sondern leitet den Benutzer auf die Login-Seite von Keycloak weiter. Dort gibt der Benutzer seine Anmeldedaten ein. Nachdem diese von Keycloak überprüft wurden, werde zwei Token erstellt. Das Identity Token beinhaltet Informationen zum angemeldeten Benutzer wie z. B. Name, Benutzername, E-Mail und die zugehörigen Gruppen. Dieses Token hat nur eine begrenzte Gültigkeit von standardmäßig 5 Minuten. Durch das zweite Token, das Refresh Token, kann durch das Frontend nach Ablauf des Identity Tokens ein neues Identity Token bei Keycloak angefragt werden, ohne das der Benutzer sich anmelden muss.   
Nachdem sich der Benutzer mit gültigen Daten eingeloggt hat, wird er von Keycloak wieder zu Prox weitergeleitet und das Frontend speichert die Token im Cache. Zusätzlich wird der Benutzer im Menü als eingeloggt angezeigt.   
Nun ist der Benutzer in der Lage, auch Aktionen auszuführen, die nur für bestimmte Gruppen möglich sind. Durch die Informationen im Identity Token, kann das Frontend bestimmen welche Aktion der Benutzer ausführen darf und zeigt die entsprechenden Buttons an. Zusätzlich werden im Backend (Project-Service) alle Put und Post Request überprüft, um auch dort die Autorisierung zu validieren. Dazu ist es notwendig, dass das Frontend bei jeder Anfrage das Identity Token im HTTP Header mitschickt, als 'bearer token'. Dadurch kann das Backend die Autorisierung prüfen und die entsprechende Aktion ausführen. 

# Konfiguration
## Realm & Clients
1) Realm anlegen über 'Add realm' und Namen eingeben.
2) Clients anelegen
2.1) Frontend: "prox-web-client"   

![Keycloak Client: Web Client](images/prox_keycloak_web_client.PNG)

2.2) Backend: "prox-project-service"   

![Keycloak Client: Project-Service](images/prox_keycloak_project_service.PNG)


## Benutzergruppen

![Keycloak: Roles](images/prox_keycloak_roleMapping.PNG)


## Benutzer anlegen
![Keycloak: User](images/prox_keycloak_dozent.PNG)
