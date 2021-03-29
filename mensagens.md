### modelos de retorno sucesso/erro

retorno 200 de requisições:
```json
{
    "message":"dados inseridos com sucesso."
}

```
retorno 404 de requisições (endpoint não existe):
```json
{
    "message": "dados não encontrados"
}
```
retorno 200 produto ou estoque não existe:

```json
{
    "message" : "dados não encontrados"
}

```
retorno 200 de atualização de dados:
```json
{
    "message": "dados atualizados com sucesso"
}
```
retorno 200 erro na alteração do dado ou inserção:
```json
{
    "error":{
        "message": "falha ao alterar/inserir dados"
    }
}
```
