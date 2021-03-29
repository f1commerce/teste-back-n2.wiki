### Request de envio de produto [POST] /produtos

POST [dominio_exemplo]/produtos

```json
{
    "produtos": [
        {
            "nome": "Caneta tinteiro plastica",
            "codigo": "CT01",
            "preco": 120,
            "campos_adicionais": [
                {
                    "campo": "Cor",
                    "valor": "azul"
                },
                {
                    "campo": "Cor da tinta",
                    "valor": "azul"
                },
                {
                    "campo": "Espessura da ponta",
                    "valor": "0.9mm"
                },
                {
                    "campo": "Material",
                    "valor": "plástico"
                }
            ],
            "estoque": [
                {
                    "cod_deposito": "RS1",
                    "estoque": 80
                },
                {
                    "cod_deposito": "RS2",
                    "estoque": 10
                }
            ]
        }
    ]
}