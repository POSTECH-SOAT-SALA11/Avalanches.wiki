# APIs

URL base: http://localhost:8080/

Swagger: http://localhost:8080/swagger-ui/index.html

## 1. Produto

### 1.1. Cadastro de Produto

- Rota: /avalanches/v1/produto

- Método HTTP: POST

Exemplo:

[CadastrarProduto.json](https://github.com/user-attachments/files/16405896/CadastrarProduto.json)

### 1.2. Consulta de Produtos Por Categoria

- Rota: /avalanches/v1/produto/{categoriaProduto}

- Método HTTP: GET

Exemplo de Requisição:

`avalanches/v1/produto/LANCHE`


### 1.3. Atualização de Produto

- Rota: /avalanches/v1/produto/{id}

- Método HTTP: PUT

Exemplo:

[AtualizarProduto.json](https://github.com/user-attachments/files/16420113/AtualizarProduto.json)


### 1.4. Exclusão de produto
- Rota: /avalanches/v1/produto/{id}
- Método HTTP: DELETE

Exemplo:

`avalanches/v1/produto/20`


## 2. Cliente

### 2.1. Cadastro de Cliente

- Rota: /avalanches/v1/cliente
- Método HTTP: POST

Exemplo de Requisição:

`{
  "nome": "Romario Silva",
  "cpf": "36184114050",
  "email": "romario.silva@example.com"
}`

### 2.2. Identificação de Cliente

- Rota: /avalanches/v1/cliente/{cpf}
- Método HTTP: GET

Exemplo:

`/avalanches/v1/cliente/36184114050`

### 2.3. Exclusão de Cliente

- Rota: /avalanches/v1/cliente/{cpf}/excluir
- Método HTTP: DELETE

Exemplo de Requisição:

`/avalanches/v1/cliente/12345678900/excluir`

## 3. Pedido

### 3.1. Cadastrar Pedido

- Rota: /avalanches/v1/pedido
- Método HTTP: POST

Exemplo:

`{
  "valor": 48,
  "dataCriacao": "2024-07-28T16:50:56.325Z",
  "dataFinalizacao": "2024-07-28T16:50:56.325Z",
  "listaProduto": [
    {
      "idProduto": 1,
      "quantidade": 1,
      "valorUnitario": 10.5
    },
    {
      "idProduto": 2,
      "quantidade": 2,
      "valorUnitario": 8.75
    },
    {
      "idProduto": 3,
      "quantidade": 1,
      "valorUnitario": 20
    }
  ],
  "IdCliente": 1
}`

### 3.2. Listagem de Pedidos

- Rota: /avalanches/v1/pedido
- Método HTTP: GET

Exemplo:

`/avalanches/v1/pedido`

### 3.3. Atualização de Status de Pedido

- Rota: /avalanches/v1/pedido/{idPedido}
- Método HTTP: PUT

Exemplo:

`avalanches/v1/pedido/2`

## 4. Pagamento

### 4.1. Webhook para status de pagamento

- Rota: /avalanches/v1/pagamento/webhook
- Método HTTP: POST

Exemplo: 

`{
  "idPedido": 1,
  "status": "APROVADO"
}`

### 4.2. Consulta status de pagamento

- Rota: /avalanches/v1/pagamento/status/{idPedido}
- Método HTTP: GET

Exemplo: `/avalanches/v1/pagamento/status/1`


# Ordem de execução para testes

1. Crie um ou mais produtos através do endpoint de "1.1. Cadastro de Produto"
2. Obtenha os Ids dos produtos através do endpoint de "1.2. Consulta de Produtos Por Categoria"
3. Crie um novo cliente através do endpoint de "2.1. Cadastro de Cliente"
4. Obtenha o Id do cliente através do endpoint de "2.2. Identificação de Cliente"
5. Crie um novo pedido através do endpoint "3.1. Cadastrar Pedido"
6. Execute o endpoint "4.1. Webhook para status de pagamento"
7. Execute o endpoint "4.2. Consulta status de pagamento"
8. Consulte os pedidos criados através do endpoint "3.2. Listagem de Pedidos"