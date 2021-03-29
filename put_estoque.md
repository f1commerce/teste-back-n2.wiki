### Endpoint de alteração de estoque [PUT] /estoque

Ex: [dominio_exemplo]/estoque

Json de requisição para alterar os dados do estoque de um produto:
```json
{
    "estoque": {
        "id_produto":1,
        "cod_deposito": "RS1",
        "estoque": 60
    }
}
```