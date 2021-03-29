### Response do endpoint [GET] /produtos
Ex: [dominio_exemplo]/produtos/{id?}

_A consulta do produto pode ser por ID do produto retornando um produto, ou sem ID retornando mais produtos._

```json
{
    "produtos": [
        {
            "id": 1,
            "nome": "Caneta tinteiro metal",
            "codigo": "CT01",
            "preco": 120,
            "campos_adicionais": [
                {
                    "campo": "Cor",
                    "valor": "cinza"
                },
                {
                    "campo": "Cor da tinta",
                    "valor": "preta"
                },
                {
                    "campo": "Espessura da ponta",
                    "valor": "0.9mm"
                },
                {
                    "campo": "Material",
                    "valor": "metal"
                }
            ],
            "estoque": [
                {
                    "cod_deposito": "RS1",
                    "estoque": 120
                },
                {
                    "cod_deposito": "RS2",
                    "estoque": 30
                },
                {
                    "cod_deposito": "RS3",
                    "estoque": -1
                }
            ]
        }
    ]
}

```
