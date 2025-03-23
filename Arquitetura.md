O **Blibliophile** segue uma arquitetura baseada em microsserviços, com:
* **Backend**: Ktor (Kotlin)
* **Frontend**: ReactJSX
* **Banco de Dados**: MariaDB
* **API de Livros**: Open Library API

### Banco de Dados
O esquema de banco de dados inclui tabelas para usuários, livros, avaliações, listas e seguidores.

[Diagrama do Banco de Dados](https://dbdiagram.io/e/67d9778e75d75cc844886edb/67dc739775d75cc844e20701)


### API de Livros
O **Bibliophile** utiliza a [Open Library API](https://openlibrary.org/developers/api) para buscar informações sobre livros.

Exemplo de requisição:
```sh
curl "https://openlibrary.org/search.json?title=1984&author=George+Orwell"
``` 