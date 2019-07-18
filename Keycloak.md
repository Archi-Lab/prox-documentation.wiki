Keycloak ist eine OpenSource Lösung zur Benutzer- und Rechteverwaltung. Keycloak wird als eigenes Microservice ausgeführt und bietet die Möglichkeit des Single Sign On. Dabei müssen sich Benutzer nur auf einer Webseite (Prox oder Coalbase) einloggen und sind dann automatisch auf der anderen auch eingeloggt.   
In diesem Projekt wird Keycloak dazu verwendet, um sicherzustellen, dass nur berechtigte Personen Projekte in Prox bearbeiten können.

# Funktion

![Keycloak](images/prox_keycloak_flow.jpg)


# Konfiguration
## Realm & Clients
1) Realm anlegen über 'Add realm' und Namen eingeben.
2) Clients anelegen
2.1) Frontend: "prox-web-client"

## Benutzergruppen

## Benutzer anlegen

