****API Samples****

1. Cadastrar produto
   Rota: /avalanches/v1/produto
   Método: Post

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


2. Cadastrar Cliente

   Rota: /avalanches/v1/cliente
   Método: Post

Exemplo de Requisição:

`{
  "nome": "Romario Silva",
  "cpf": "36184114050",
  "email": "romario.silva@example.com"
}`