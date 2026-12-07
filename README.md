# pi-harness-engines

Manifiesto firmado de motores para **Pi // HARNESS**. Este repositorio **no contiene código**: solo la lista de versiones validadas de cada motor y sus SHA-256 (`engines.json`), junto con su firma.

## Ficheros

- `engines.json`: versiones validadas, hashes y Team ID. Se publica solo tras pasar la validación de la app.
- `engines.json.minisig`: firma minisign (Ed25519) de `engines.json`.
- `minisign.pub`: clave pública con la que la app verifica la firma. La clave privada no está en ningún sitio público.

## Verificar a mano

```sh
minisign -V -p minisign.pub -m engines.json -x engines.json.minisig
```
