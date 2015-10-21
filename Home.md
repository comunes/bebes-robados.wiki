# API

Obtener una persona (usuario) por su id:

`curl -X GET http://localhost:3000/api/find/person/tMBL9Mg8doBixsT7P`

Respuesta:

```bash
{
  "_id": "tMBL9Mg8doBixsT7P",
  "username": "vjrj",
  "profile": {
    "redesSociales": [
      {
        "url": "http://twitter.com/vjrj/"
      }
    ]
  }
}
```

Obtener una persona por su username: 

`curl -X GET http://localhost:3000/api/find/person/u/vjrj`

resultado:

```bash
  {
  "_id": "tMBL9Mg8doBixsT7P",
  "username": "vjrj",
  "profile": {
    "redesSociales": [
      {
        "url": "http://twitter.com/vjrj/"
      }
    ]
  }
```

Obtener todas las personas/usuarios:

`curl -X GET http://localhost:3000/api/find/persons`

Resultado:

```bash
[
  {
    "_id": "eGehS966BPe7tZduY",
    "username": "admin"
  },
  {
    "_id": "tMBL9Mg8doBixsT7P",
    "username": "vjrj",
    "profile": {
      "redesSociales": [
        {
          "url": "http://twitter.com/vjrj/"
        }
      ]
    }
  },
  {
    "_id": "cnAhdf94h4N8MaJGQ",
    "username": "vjrj2",
    "profile": {}
  },
(...)
```

Consulta de todos los bebes y por id:

```bash
curl -X GET http://localhost:3000/api/find/bebes
curl -X GET http://localhost:3000/api/find/bebe/wSqJwTnKgs3aTq8WS
```

El campo `familiar` en `bebes` enlaza con las personas.

Otros (provincias, etc): 

```bash
curl -X GET http://localhost:3000/api/find/provincias
curl -X GET http://localhost:3000/api/find/provincia/50
curl -X GET http://localhost:3000/api/find/municipios
curl -X GET http://localhost:3000/api/find/municipio/id/7
curl -X GET http://localhost:3000/api/find/municipio/prov/4
```