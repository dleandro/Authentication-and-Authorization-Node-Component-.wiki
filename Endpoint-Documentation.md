O nosso componente node fornece uma REST API, que permite ao cliente acessar, visualizar e monitorizar toda a informação relativa a um utilizador que está disponível. 
Existem variados usos e implementações para esta REST API, eis alguns exemplos.

* Construção de um website que pretenda ser acessivel por utilizadores registados
* Desenvolvimento de uma aplicação com acesso a dados restrito
* Construção de uma aplicação mobile que procure a implementação de um sistema de hierarquiade utilizadores

Este módulo providência os meios para uma gestão segura e correta de utilizadores para os propósitos de criação tanto de software comercial como de software não comercial.

### Aplicações que usam a API:
* None yet

# Detalhes dos Endpoint
A API está disponível em http://localhost:8082

### GET http://localhost:8082/user
Requer: Autenticação com um dos protocolos disponíveis.


Disponível no **backoffice** fornecido.

Retorna a lista de todos os objetos [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) presentes na base de dados.
```json
response: [
{
  id: 1,
  username: "exampleUsername1"
},
{
  id: 2,
  username: "exampleUsername2"
},
{
  id: 3,
  username: "exampleUsername3"
}]
```
### POST http://localhost:8082/user
Disponível no **backoffice** fornecido.

Regista um novo [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) na base de dados.

```json
body: {
      username: "newName",
      password: "newPass"
}
```
### GET http://localhost:8082/user/:id
Retorna a informação(id e username) relativa ao [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) especificado pelo id como parametro.

### DELETE http://localhost:8082/user/:id
Disponível no **backoffice** fornecido.

Apaga o [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) especificado pelo id como parametro, da base de dados.

### PUT http://localhost:8082/user/:id/username
Disponível no **backoffice** fornecido.

Altera o username do [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) especificado pelo parametro id, com o valor de username passado no body do pedido.
```json
body: {
      username: "UpdatedName"
}
```

### PUT http://localhost:8082/user/:id/password
Disponível no **backoffice** fornecido.

Altera a password do [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) especificado pelo parametro id, com o valor de password passado no body do pedido.
```json
body: {
      password: "UpdatedPass"
}
```
***

## Objetos da API
### User
* Descreve um utilizador registado na aplicação
```json
user: {
  id: 3,
  username: "exampleUsername",
  password: "examplepass"
}
```