URL base: http://localhost:8081/

Swagger: http://localhost:8081/swagger-ui/index.html

## 1. Produto

### 1.1. Cadastro de Produto

- Rota: /avalanches/v1/produto

- Método HTTP: POST

Exemplo de Requisição:

`{
  "valor": 10,
  "quantidade": 30,
  "categoria": "LANCHE",
  "nome": "XAvalanche",
  "descricao": "XAvalanche com molho da casa",
  "imagens": [
    {
      "id": 0,
      "nome": "XAvalanche_frente",
      "descricao": "Imagem XAvalanche",
      "tipoConteudo": "jpg",
      "tamanho": 10,
      "conteudo": [
        "1"
      ]
    }
  ]
}`

### 1.2. Consulta de Produto

- Rota: /avalanches/v1/produto/{categoriaProduto}

- Método HTTP: GET

Exemplo de Requisição:

`avalanches/v1/produto/LANCHE`


### 1.3. Atualização de Produto

- Rota: /avalanches/v1/produto/{id}

- Método HTTP: PUT

Exemplo de Requisição:

`{
  "id": 0,
  "valor": 10,
  "quantidade": 30,
  "categoria": "LANCHE",
  "nome": "XAvalanche",
  "descricao": "XAvalanche com molho da casa",
  "imagens": [
    {
      "id": 0,
      "nome": "XAvalanche_frente",
      "descricao": "Imagem XAvalanche",
      "tipoConteudo": "jpg",
      "tamanho": 10,
      "conteudo": [
        "1"
      ]
    }
  ]
}`

### 1.4. Exclusão de produto
- Rota: /avalanches/v1/produto/{id}
- Método HTTP: DELETE

Exemplo de Requisição:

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

Exemplo de Requisição:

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

Exemplo de Requisição:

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

### 3.2. Listagem de Pedido

- Rota: /avalanches/v1/pedido
- Método HTTP: GET

Exemplo de Requisição:

`/avalanches/v1/pedido`

### 3.3. Atualização de Status de Pedido

- Rota: /avalanches/v1/pedido/{idPedido}
- Método HTTP: PUT

Exemplo de Requisição:

`/avalanches/v1/pedido`