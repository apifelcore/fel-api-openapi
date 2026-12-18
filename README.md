# API FelCore — especificación OpenAPI

Especificación [OpenAPI 3.0](openapi.json) de la API FEL de [API FelCore](https://apifelcore.com): emisión, anulación, consulta y descarga de documentos tributarios electrónicos (DTE) de Guatemala mediante Agencia Virtual de la SAT.

API FelCore es una plataforma privada e independiente de la SAT.

- Documentación interactiva: <https://apifelcore.com/api/documentation>
- Guía pública: <https://apifelcore.com/documentacion/api-agencia-virtual>
- Ejemplos listos para correr en 8 lenguajes: [fel-api-ejemplos](https://github.com/apifelcore/fel-api-ejemplos)

## Qué cubre

| Grupo | Rutas |
|---|---|
| Autenticación | `POST /login`, `POST /logout` |
| Facturas y documentos | `emitir-factura`, `emitir-factura-cambiaria`, notas de crédito, débito, abono y envío, recibo por anticipo |
| Combustibles | `emitir-factura-combustible`, `emitir-factura-cambiaria-combustible` |
| Entidades no lucrativas | `emitir-recibo`, `emitir-recibo-donacion` |
| Operación | `anular-documento`, `consultar-documentos`, `descargar-pdf`, `descargar-xml`, `json`, `nombre-receptor`, `nombre-receptor-cui` |
| Integradores | `/v1/integrador/*`: catálogos, clientes, inscripciones y boletas |

Servidor: `https://apifelcore.com/api`. Producción y sandbox usan la misma URL; el modo lo define el token.

## Empezar en sandbox

1. Crea una cuenta gratis en <https://apifelcore.com/register>. El registro entrega un token sandbox válido por un año y el NIT de un cliente de prueba.
2. Envía `Authorization: Bearer <token>`, `Accept: application/json` y, en el cuerpo, el `nit` del cliente. En sandbox no hace falta `token_fel`.
3. Las autorizaciones sandbox empiezan con `00000000-` y no tienen validez fiscal.

## Usar la especificación

**Postman o Insomnia:** *Import* → archivo `openapi.json` o la URL raw de este repositorio. Se crea la colección con todas las rutas; define la variable del token Bearer.

**Generar un cliente** con [openapi-generator](https://openapi-generator.tech) (Docker, sin instalar nada):

```bash
docker run --rm -v "$PWD:/local" openapitools/openapi-generator-cli:v7.10.0 generate \
    -i /local/openapi.json \
    -g python \
    -o /local/cliente-python
```

Cambia `-g` por `typescript-fetch`, `php`, `go`, `java`, `csharp`, `rust` u otro [generador](https://openapi-generator.tech/docs/generators). Verificado con `typescript-fetch` y `python`.

## Reglas importantes

- **Timeout al emitir o anular:** no reintentes a ciegas. SAT pudo haber emitido el DTE; consúltalo con `consultar-documentos` antes de volver a enviar.
- **Errores:** `401` token inválido, `403` plan o permiso, `422` validación, `429` límite (respeta `Retry-After`), `502`/`503`/`504` SAT no disponible.
- **Soporte:** cada respuesta trae `X-Correlation-ID`; inclúyelo al reportar un problema.
- Nunca envíes `password`, `password_fel` ni `token_fel` en el query string; la API responde `400`.

## Licencia

[MIT](LICENSE). La especificación describe el servicio de API FelCore; usar la API requiere una cuenta.
