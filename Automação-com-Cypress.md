# Introdução:
Este projeto consiste no uso do Cypress com JavaScript para automação de testes E2E e também testes integrados validando APIs.
Para esta automação foram utilizadas as seguintes URLs

 Frontend: https://front.serverest.dev/

 Swagger API: https://serverest.dev/

# Cenários de testes:
Os cenários automatizados foram:
## E2E: FrontEnd
**CT001** – Realizar cadastro com sucesso

   Dado que o usuário acessa o Serverest

   Quando clica em “Cadastre-se”

   E preenche os campos referente ao cadastro com dados corretos

   E clica em “Cadastrar”

   Então deverá ter o cadastro realizado com sucesso visualizando a mensagem "Cadastro realizado com sucesso"

   E ser direcionado para a Home

***

**CT002**– Realizar login com sucesso

Dado que o usuário acessa o Serverest

Quando preenche os campos de login com dados corretos

E clica em “Entrar”

Então deverá ser direcionado para a home do Serverest

***


**CT003** –  Realizar adição de Produto na lista de compras 

Dado que o usuário realiza login no Serverest

Quando clica em um produto para adicionar na lista de compras

Então o produto deverá ser adicionado normalmente na lista de compras

***


**CT004** –  Realizar exclusão de Produto na lista de compras 

Dado que o usuário realiza login no Serverest

E clica em “Listar” em Listar Produtos

Quando clica em “Excluir” no produto da lista

Então o produto deverá ser excluído normalmente visualizando a mensagem "Seu carrinho está vazio"


***


## Integração: API
Os cenários automatizados foram:
* Realizar login;
* Cadastrar novo produto;
* Cadastro de nova lista de produtos;
* Listar produto específico;
* Listar todos os produtos;
* Excluir produto especifico;
* Listar produto;






