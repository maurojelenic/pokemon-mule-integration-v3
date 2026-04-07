# Pokemon Mule Integration v3

Versión simplificada para minimizar errores de compilación en Studio.

## Endpoints
- GET /health
- GET /pokemon/{idOrName}

## Manejo de errores
- 400: parámetro faltante
- 404: Pokémon no encontrado
- 503: conectividad
- 504: timeout
- 500: error interno
