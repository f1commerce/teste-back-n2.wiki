### Endpoint para consulta de estoque [GET] /estoque

[dominio_exemplo]/estoque/{id_produto}/{cod_deposito?}

_obrigatoriedade uso do id_produto para consulta de estoques e opcional uso de cod_deposito para trazer o estoque específico._

```json
{
    "estoque": [
        {
            "id_produto": 1,
            "cod_deposito": "RS1",
            "estoque": 120
        },
        {
            "id_produto": 1,
            "cod_deposito": "RS2",
            "estoque": 30
        },
        {
            "id_produto": 1,
            "cod_deposito": "RS3",
            "estoque": -1
        }
    ]
}
```