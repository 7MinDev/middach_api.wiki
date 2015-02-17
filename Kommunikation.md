# Kommunikation API

Hier beschreibe ich wie die Kommunikation mit dem REST-API aussehen sollte.

## Access Token / Bearer Token

Das ganze Zeugs zum Verwalten von Kantinen, Speiseplänen, und und und ist über einen OAuth2-Server gesichert, d.h. an die Methoden kommt man nur nach einer erfolgreichen Authorisierung (Login), wo man einen Access Token bekommt. Mit diesem hat man dann Zugriff auf (erstmal) alles. Danach könnte man sich noch überlegen, einzelne Endpoints mit Berechtigungen auszustatten.

### Login

Wie in [RFC 6749](https://datatracker.ietf.org/doc/rfc6749) unter 2.3.1 beschrieben, müssen die folgenden Parameter im Request-Body `x-www-form-urlencoded` mitgeschickt werden.

`grant_type`, `client_id`, `client_secret`, `username` und `password`.

Die URI um sich "einzuloggen", also einen Access-Token abzuholen, ist `/login`.
Grant-Type ist in unserem Fall `password`, der es erlaubt, dass Resource-Owner sich über Username und Password authentifizieren können.
Der OAuth-Seeder erstellt einen Test-Client, mit dem man Login-Requests testen kann. Diese Test-Daten sehen folgendermaßen aus:

* `client_id` - `testClient`
* `client_secret` - `testSecret`
* `username` - `testuser@test.de` (oder auch `testuser`)
* `password` - `test` 

Ein kompletter Request sieht also folgendermaßen aus:

```
POST /token HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=testuser&password=test
&client_id=testClient&client_secret=testSecret
```

### Login-Response

#### Fehlende Parameter

Fehlen Parameter und/oder wurden nicht richtig übergeben, bekommt man einen `HTTP_BAD_REQUEST` (400) mit der jeweiligen Fehlermeldung, beispielsweise:

```json
{
    "error": "invalid_request",
    "error_description": "The request is missing a required parameter, includes an invalid parameter value, includes a parameter more than once, or is otherwise malformed. Check the \"grant_type\" parameter."
}
```

#### Client Credentials falsch

Geht die Authentifizierung schief (z.B. falsches Passwort oder Benutzername) bekommt man ein `HTTP_UNAUTHORIZED` (401) zurück.

```json
{
    "error": "invalid_credentials",
    "error_description": "The user credentials were incorrect."
}
```

#### Erfolgreicher "Login"

Ist alles ok, gibt es ein `HTTP_OK` (200) mit (beispielsweise) folgendem Inhalt:

```json
{
    "access_token": "Xa9LkAXNZOl5lqMBR7lxjQ3zA3AI3LTRIp0cvTLw",
    "token_type": "Bearer",
    "expires_in": 604800,
    "refresh_token": "mDhW9CQTe4MC8wzBhUt6GivCmWdL3mAqsddBkaSF"
}
```

Damit ist der User authentifiziert und man kann jetzt mithilfe des Access-Tokens auf geschützte Ressourcen zugreifen.

## Zugriff API

Um nun auf geschützte Ressourcen zugreifen zu können, nimmt man den erhaltenen Token-Typ & Access-Token und setzt bei jedem Request einen `HTTP_Authorization`-Header, z.B.

`Authorization: Bearer Xa9LkAXNZOl5lqMBR7lxjQ3zA3AI3LTRIp0cvTLw`

## Token refreshen

__TODO__

## Ausloggen / Access Token verwerfen

`/logout` aufrufen. (Authorization Header muss gesetzt sein)