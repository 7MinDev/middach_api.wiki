# Kommunikation API

Hier beschreibe ich wie die Kommunikation mit dem REST-API aussehen sollte.

## Access Token / Bearer Token

Das ganze ist über einen OAuth2-Server gesichert, d.h. an die Ressourcen kommt man nur nach einer erfolgreichen Authorisierung (Login), wo man einen Access Token bekommt. Mit diesem hat man dann Zugriff auf (erstmal) alles. Da könnte man sich noch überlegen, einzelne Endpoints mit Berechtigungen auszustatten.

### Login
Ein Request für den Login sieht so aus:



## Access Token erneuern

_TODO_

## Zugriff API

_TODO_

## Ausloggen / Access Token verwerfen

_TODO_