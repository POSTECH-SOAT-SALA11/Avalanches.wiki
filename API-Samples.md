****API Samples****

Cadastrar Produto

Post

/avalanches/v1/produto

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

Cadastrar Cliente

Post

`{
  "nome": "Romario Silva",
  "cpf": "36184114050",
  "email": "romario.silva@example.com"
}`