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

### GET http://localhost:8082/list
Disponível no **backoffice** fornecido.

Retorna o conjunto de todos os objetos [List](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#lists).

### POST http://localhost:8082/list
Disponível no **backoffice** fornecido.

Adiciona um novo objeto [List](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#lists) com a informação enviada no body do pedido á base de dados.
```json
body: {
  user: 6,
  LIST: "NewList",
  start_date: "2020-04-09 02:55:05",
  end_date: "2020-06-09 02:55:05",
  updater: 10,
}
```

### DELETE http://localhost:8082/list/:id
Disponível no **backoffice** fornecido.

Apaga a [List](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#lists) especificada pelo parâmetro id 

### GET http://localhost:8082/list/active
Disponível no **backoffice** fornecido.

Retorna a coleção de [Lists](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#lists) que se encontram ativas no momento.

### GET http://localhost:8082/list/active/user/:id
Disponível no **backoffice** fornecido.

Retorna a coleção de [Lists](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#lists) ativas relativas ao [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) especificado no parâmetro id.

### GET http://localhost:8082/role
Disponível no **backoffice** fornecido.

Retorna o conjunto de todos os objetos [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) presentes na base de dados.

### POST http://localhost:8082/role
Disponível no **backoffice** fornecido.

Adiciona um novo objetos [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) na base de dados.
```json
body: {
  role: {
  id: 5,
  role: "admin",
  parent_role: 2
}}
```

### DELETE http://localhost:8082/role/:id
Disponível no **backoffice** fornecido.

Apaga o objetos [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) especificado por id, da base de dados.

### GET http://localhost:8082/role/:id
Disponível no **backoffice** fornecido.

Retorna o objetos [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) especificado por id.

### GET http://localhost:8082/users-roles
Disponível no **backoffice** fornecido.

Retorna o conjunto de todos os objetos [Users_Roles](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#users_roles) presentes na base de dados.

### POST http://localhost:8082/users-roles
Disponível no **backoffice** fornecido.

Adiciona um novo objeto [Users_Roles](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#users_roles) à base de dados, conectando um [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) a um [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user)
```json
body: {
  user: 1,
  role: 2
}
```

### GET http://localhost:8082/users-roles/active
Disponível no **backoffice** fornecido.

Retorna todos os objetos [Users_Roles](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#users_roles) que se encontram no estado "active".

### GET http://localhost:8082/users-roles/active/user/:id
Disponível no **backoffice** fornecido.

Retorna a lista de [Roles](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) do [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) representado por id que se encontram no estado "active".

### GET http://localhost:8082/users-roles/:role-id/user/:id
Disponível no **backoffice** fornecido.

Retorna um [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) especificado por role-id do [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) representado por id.

### GET http://localhost:8082/permission
Disponível no **backoffice** fornecido.

Retorna o conjunto de todos os objetos [Permission](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#permission) presentes na base de dados.

### POST http://localhost:8082/permission
Disponível no **backoffice** fornecido.

Adiciona um novo objeto [Permission](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#permission) à base de dados.
```json
body: {
  method: "GET",
  path: "/homepage"
}
```
### DELETE http://localhost:8082/permission
Disponível no **backoffice** fornecido.

Apaga o objeto [Permission](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#permission) correspondente ao representado no body do pedido.
```json
body: {
  method: "GET",
  path: "/homepage"
}
```

### POST http://localhost:8082/roles-permission
Disponível no **backoffice** fornecido.

Adiciona um novo objeto [Roles_Permission](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles_permission) à base de dados, conectando um [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) a uma [Permission](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#permission) .
```json
body: {
  role: 2,
  permission: 1
}
```
### DELETE http://localhost:8082/roles-permission
Disponível no **backoffice** fornecido.

Remove uma [Permission](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#permission) da lista de permissões de um [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles).
```json
body: {
  role: 2,
  permission: 1
}
```

### GET http://localhost:8082/authentication/login/google
Endpoint de redirect após login pela google

### GET http://localhost:8082/authentication/login/saml
Endpoint para efetuar autenticação SAML

### GET http://localhost:8082/authentication/login/azureAD
Endpoint para efetuar login pelo idp da Azure

### POST http://localhost:8082/authentication/login
Endpoint para efetuar login normal

### POST http://localhost:8082/authentication/logout
Endpoint para efetuar logout.

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
# Em Desenvolvimento

* http://localhost:8082/config/google
* http://localhost:8082/config/azureAD
* http://localhost:8082/config/database
* http://localhost:8082/change-user-status
* http://localhost:8082/user-history

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

***

## Objetos da API e Estrutura de dados
* Esta API implementa um modelo de dados relacional em mariaDB, como tal, a base de dados cumpre a seguinte estrutura:
 
### User
* Descreve um utilizador registado na aplicação
```json
user: {
  id: 3,
  username: "exampleUsername",
  password: "examplepass"
}
```
### Lists
* Descreve as listas a que um determinado utilizador pode ser sancionado
```json
lists: {
  id: 2,
  user_id: 6,
  LIST: "BlackList",
  start_date: "2020-04-09 02:55:05",
  end_date: "2020-06-09 02:55:05",
  updater: 10,
  password: 1
}
```
### Roles
* Representa os vários cargos que podem ser atribuídos a um utilizador, os roles seguem uma estrutura hierárquica sendo assim passível de representar em forma de árvore.
```json
roles: [{
  id: 2,
  role: "developer",
  parent_role: "1"
},{
  id: 1,
  role: "admin",
  parent_role: NULL
}]
```
Tal como está demonstrado no código acima o role "developer" é um filho do role "admin", ou seja, o cargo "admin" terá sempre as permissões que o cargo  "developer" tem, mais outras permissões exclusivas de "admin".

### Users_Roles
* Representa a ligação entre [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user) e [Roles](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles), demonstrando o [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) de cada [User](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user).
```json
users_roles: {
  id: 2,
  user_id: 1,
  role_id: 2,
  start_date: "2020-04-09 02:55:05",
  end_date: NULL,
  updater: "developer"10,
  active: "1"
}
```

### Permission
* Descreve os endpoints da API que precisam de permissões para serem acedidos
```json
permission: [{
  id: 2,
  method: "POST",
  path: "/backoffice"
},{
  id: 1,
  method: "GET",
  path: "/backoffice"
}]
```

### Roles_Permission
* Indica quais roles tem acesso a quais endpoints
```json
roles_permission: [{
  role: 1,
  permission: 1
},{
  role: 1,
  permission: 2
}]
```
No exemplo representado acima o [Role](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#roles) com o id 1 ("admin") tem permissões para aceder aos endpoints GET "/backoffice" e POST "/backoffice"

### Users_History
* Registo de todos os logins dos [Users](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/wiki/Endpoint-Documentation#user)
```json
roles_permission: {
  user_id: 1,
  DATE: "2020-04-09 02:55:05",
  description: "Login using azure idp with saml protocol"
}
```