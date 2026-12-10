# SmartShopList 

[![licença MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](https://github.com/louresb/SmartShopListApp/blob/main/LICENSE)
![Selo de status de desenvolvimento](https://img.shields.io/badge/Status-Completed-green)

Esta é uma aplicação de lista de compras desenvolvida usando C#, .NET e ASP.NET. Ela permite que os usuários gerenciem suas listas de compras, produtos e carrinhos de compras.

## Funcionalidades

- Criar, consultar, atualizar e excluir listas de compras.
- Criar, consultar, atualizar e excluir produtos.
- Criar, consultar, atualizar e excluir carrinhos de compras.
- Adicionar e remover produtos dos carrinhos de compras.
- Adicionar e remover carrinhos das listas de compras.
- Atualizar a quantidade de um produto em um carrinho de compras.
- Calcular o preço total das listas de compras e dos carrinhos de compras.

## Tecnologias Utilizadas

- C#
- .NET
- ASP.NET
- Microsoft.AspNetCore.Mvc
- Entity Framework Core
- SQLite

## Instalação

1. Clone o repositório: 

```powershell

git clone https://github.com/louresb/SmartShopListApp

```

2. Navegue até o diretório do projeto:

```powershell

cd SmartShopListApp

```

3. Compile o projeto:

```powershell

dotnet build

```


4. Execute o projeto:

```powershell

dotnet run

```

5. Acesse a aplicação pela URL: https://localhost: &lt;port&gt;

## Endpoints da API

### ProductController

- `GET /api/product` - Obter todos os produtos.
- `GET /api/product/{id}` - Obter um produto por ID.
- `POST /api/product` - Criar um novo produto.
- `PUT /api/product/{id}` - Atualizar um produto por ID.
- `DELETE /api/product/{id}` - Excluir um produto por ID.

### ShoppingCartController

- `GET /api/shoppingcart` - Obter todos os carrinhos de compras.
- `GET /api/shoppingcart/{id}` - Obter um carrinho de compras por ID.
- `POST /api/shoppingcart` - Criar um novo carrinho de compras.
- `POST /api/shoppingcart/{cartId}/addproduct/{productId}` - Adicionar um produto a um carrinho de compras.
- `PUT /api/shoppingcart/{id}` - Atualizar um carrinho de compras por ID.
- `PUT /api/shoppingcart/{cartId}/updateproduct/{productId}` - Atualizar a quantidade de um produto em um carrinho de compras.
- `DELETE /api/shoppingcart/{id}` - Excluir um carrinho de compras por ID.
- `DELETE /api/shoppingcart/{cartId}/removeproduct/{productId}` - Remover um produto de um carrinho de compras.

### ShoppingListController

- `GET /api/shoppinglist` - Obter todas as listas de compras.
- `GET /api/shoppinglist/{id}` - Obter uma lista de compras por ID.
- `POST /api/shoppinglist` - Criar uma nova lista de compras.
- `POST /api/shoppinglist/{listId}/addcart` - Adicionar um carrinho de compras a uma lista de compras.
- `PUT /api/shoppinglist/{id}` - Atualizar uma lista de compras por ID.
- `DELETE /api/shoppinglist/{id}` - Excluir uma lista de compras por ID.
- `DELETE /api/shoppinglist/{listId}/removecart/{cartId}` - Remover um carrinho de compras de uma lista de compras.

## Exemplos

### Criar um novo carrinho de compras

Para criar um novo carrinho de compras, envie uma requisição POST para `/api/shoppingcart` com o seguinte payload JSON:

```json
{
"name": "My Shopping Cart",
"shoppingListId": 1
}
```
### Obter todas as listas

Para obter todos os produtos, envie uma requisição GET para `/api/list`.


### Adicionar um produto ao carrinho de compras

Para adicionar um produto ao carrinho de compras, envie uma requisição POST para `/api/shoppingcart/{shoppingcartId}/addproduct/{productId}` com o seguinte payload JSON: 

```json
{
"quantity": 3
}
```
## Capturas de tela

<div align="center">

### Post / addproduct / addcart
<img src="https://github.com/louresb/SmartShopListApp/assets/103293696/c80f0513-7acd-4d4e-b988-eb5b9e90d739" width="400" height="380"> <img src="https://github.com/louresb/SmartShopListApp/assets/103293696/4ea1d31f-741d-4dad-9558-8c0143ba1ac7" width="400" height="380">

### Get / GetbyId / Put / updateproduct / updateshoppinglist
<img src="https://github.com/louresb/SmartShopListApp/assets/103293696/97fa6a24-6fec-4897-b555-fd131cc3a5b9" width="400" height="380"> <img src="https://github.com/louresb/SmartShopListApp/assets/103293696/8ec3f2a5-5406-484b-88f1-57851cc5f817" width="400" height="380">

### Delete / removeproduct / removecart
<img src="https://github.com/louresb/SmartShopListApp/assets/103293696/bd383253-a6cd-4e6d-9223-0df8188cb5e3" width="400" height="380">

</div>

## Contribuição

Contribuições são bem-vindas! Se encontrar algum problema ou tiver sugestões de melhorias, abra uma issue ou envie um pull request.

## Licença
[Licença MIT](https://github.com/louresb/SmartShopListApp/blob/main/LICENSE) © [Bruno Loures](https://github.com/louresb)
