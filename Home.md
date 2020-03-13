# Authentication and Authorization Node component

## Alunos:

João Barata nº 44857 +351 918673224 [A44857@alunos.isel.pt](mailto:A44857@alunos.isel.pt)

Diogo Leandro nº 44868 +351 967564849 [A44868@alunos.isel.pt](mailto:A44868@alunos.isel.pt)

Tiago Matias nº 44827 +351 910891726 [A44827@alunos.isel.pt](mailto:A44827@alunos.isel.pt)

## Coordenador:

Eng. João Pereira [**joao.pereira@gfi.world**](mailto:joao.pereira@gfi.world)

Data:10/03/2020

## Introdução:

Nos dias que correm existe uma enorme necessidade de garantir e confirmar a identidade de utilizadores, principalmente no contexto de desenvolvimento aplicacional, como tal este será o tema abordado neste projecto. Dois conceitos importantes acerca deste tema são a autenticação e a autorização de utilizadores. 
Autenticação é o ato de confirmar a identidade de alguém e é necessária para percebermos que autorizações tem o utilizador autenticado. 
Autorização representa um meio para condicionar o acesso a determinados recursos privados. Assim sendo, o objectivo deste projecto é simplificar e automatizar todo este processo de autenticação e autorização de utilizadores. Este projecto consiste num módulo NodeJS que recebe dados de utilizadores que se tentam autenticar e devolve um objecto JSON com as permissões desse determinado utilizador.

_&quot;There is little point in doing a project that merely regurgitates the work of others. Your own though, ideas and developments are important, and these are what people reading your report are interested in. Through your project you will develop not only your own skills, but also the ideas and work of others.&quot;_

 ![](https://raw.githubusercontent.com/dleandro/Authentication-and-Authorization-Node-Component-/master/Diagram.png)

## Objectivos:

* Desenvolver ferramentas genéricas que possam ser desenvolvidas por third parties

* Desenvolver competências de trabalho escolar crítico e independente

* Adquirir conhecimento sobre os diferentes protocolos de rede e de autenticação

* Garantir comunicações seguras e identificadas

* Garantir que é devidamente cumprido o **RGPD** (Regulamento Geral de Protecção de Dados)

* Discutir padrões de arquitectura procurando uma solução geral e reutilizável

* Aplicar conhecimentos adquiridos no percurso académico pelos intervenientes

* Adquirir e consolidar conhecimentos sobre Aplicações Web

* Adquirir e demonstrar conhecimentos e habilidades de programação em JavaScript



## Justificação:
O projecto permitirá aos alunos aplicar desenvolver e fortalecer, conhecimentos adquiridos ao longo do percurso académico tais como Programação Assincrona, Desenvovimento de API's e desenvolvimento de sistemas de informação seguindo os protocolos comuns da indústria. Como tal este servirá como momento pedagógico para os intervenientes, preparando-os para situações de mundo real e proporcionando-lhes não só as competências teóricas mas também o know-how cada vez mais relevante no mundo do trabalho.

Este projecto é, na sua grande maioria, baseado em autenticação e autorização de clientes ao servidor, como tal, este tópico exigirá aos alunos a aquisição de habilidades técnicas no uso das tecnologias Kerberos, openId e SAML. É evidente a existência e necessidade de realizar um produto com alto nível de segurança para tal, é necessário existir uma profunda análise em cada decisão tomada.

## Scope:

O projecto a realizar deve ser genérico e modular, ou seja, não pode restringir a web app que o integra a uma determinada estrutura visto que tem como objectivo ser incorporado numa aplicação preexistente da gfi.
Embora a elaboração do projecto siga as directivas e ideais da gfi idealmente, qualquer aplicação web que pretenda utilizar o módulo, poderá fazê-lo se respeitar o protocolo do mesmo.

### Este modulo permite:
* Autorizar e autenticar utilizadores a uma determinada aplicação de forma simples 
* Gerir e controlar as permissões de acesso a recursos por determinados utilizadores
* Gestão de diferentes sessões de um mesmo utilizador em diferentes clientes.

## Approach and deliverables:
Este projecto será realizado utilizando a linguagem Javascript pois consideramos ser a linguagem mais apropriada para desenvolvimento de aplicações web onde será também utilizado o NodeJS como interpretador javascript devido á sua performance e escalabilidade.
Para a gestão da base de dados iremos usar o MYSQL/MariaDB pois este projecto irá ser integrado futuramente com um módulo que utiliza também MYSQL/MariaDB.
Serão utilizados padrões/protocolos de autenticação e autorização tais como o SAML ,OAuth e Kerberos.
O OpenID irá também ser utilizado para inserir uma camada de identidade ao protocolo OAuth.


## Obstáculos:
Este projecto requer que exista bastante pesquisa e bastante espírito critico sempre em busca de maximizar a eficiência e garantir a segurança durante todo o processo de autenticação.
Como este projecto utiliza também as identidades dos diferentes clientes, poderá ser um obstáculo encontrar uma solução que respeite o Regulamento Geral sobre a Protecção de Dados.
O gerenciamento de diferentes sessões do mesmo utilizador também pode vir a ser um obstáculo neste projecto, visto ser um desafio diferente do que os alunos tem encontrado ao longo da sua carreira.




## PLANO DO PROJECTO:
![](https://github.com/dleandro/Authentication-and-Authorization-Node-Component-/blob/master/PlanoDeTrabalho.png)