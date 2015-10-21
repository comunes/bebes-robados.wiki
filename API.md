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

Consulta de todos los bebes y por id (aquí está la chicha):

`curl -X GET http://localhost:3000/api/find/bebes | head 40`

se obtiene: 

```bash
  {
    "_id": "Qi2nCzDjMaf62FJ8A",
    "motivoMuerte": "Mauris enim leo, rhoncus sed, vestibulum sit amet, cursus id, turpis. Integer aliquet, massa id lobortis convallis, tortor risus dapibus augue, vel accumsan tellus nisi eu orci. Mauris lacinia sapien quis libero.\n\nNullam sit amet turpis elementum ligula vehicula consequat. Morbi a ipsum. Integer a nibh.\n\nIn quis justo. Maecenas rhoncus aliquam lacus. Morbi quis tortor id nulla ultrices aliquet.",
    "fechaFallecimientoEsAprox": false,
    "fechaNacimientoEsAprox": true,
    "posibilidadPruebasADN": true,
    "sepulturaTemporalPruebasADN": true,
    "enOsarioComun": true,
    "entierroPorHospital": false,
    "vistoCadaver": false,
    "nombreCompletoMedico": "Deborah Flores",
    "nombreCompletoMatrona": "Jimmy Campbell",
    "nombreCompletoEnfermera": "Joshua Green",
    "buscasBebe": true,
    "lugarNacimientoProvincia": "9",
    "lugarNacimientoMunicipio": "4",
    "lugarNacimientoLatitud": "15.56667",
    "lugarNacimientoLongitud": "-89.81667",
    "sexo": "Mujer",
    "lugarNacimiento": "3386 Division Pass, Poxin, China",
    "cementerioEnterrado": "5 Arizona Court, Poxin, China",
    "parentesco": "Cónyuge",
    "familiar": "b3h2s93ZjoamF7vsh"
  },
(...)
```
O para obtener un bebe en concreto:

`curl -X GET http://localhost:3000/api/find/bebe/Qi2nCzDjMaf62FJ8A`


El campo `familiar` en `bebes` enlaza con las personas/usuarios.

Otros datos (provincias, etc): 

```bash
curl -X GET http://localhost:3000/api/find/provincias
curl -X GET http://localhost:3000/api/find/provincia/50
curl -X GET http://localhost:3000/api/find/municipios
curl -X GET http://localhost:3000/api/find/municipio/id/7
curl -X GET http://localhost:3000/api/find/municipio/prov/4
```