(...Em construção)

## Introdução

Aqui será mostrado um exemplo a partir de um projeto do archetype onde a idéia é que o sistema seja acessado por várias empresas e cada empresa veja apenas os seus dados.

Sobre o assunto segue algumas leituras recomendadas:

* [Transforme aplicações web em serviços Multi Tenant (Devmedia)](http://www.devmedia.com.br/transforme-aplicacoes-web-em-servicos-multi-tenant/28881)
* [Um produto para muitos clientes: implementando multitenancy (Caelum)](http://blog.caelum.com.br/um-produto-para-muitos-clientes-implementando-multitenancy/)

Existem diferentes formas para que isso seja feito, mas nesse exemplo as entidades possuirão um relacionamento com a empresa (através de uma coluna `empresa_id`) e cada usuário será de uma empresa, assim um usuário não consegue visualizar dados de outra empresa.

O projeto possuirá as seguintes características:

* Cada usuário será vinculado a **UMA** empresa, sendo que a empresa pode ter **N** usuários
* Existe a possibilidade de se criar um **super usuário**, e ele tem acesso a visualizar todos os dados. Este usuário deve ser considerado como o administrador do sistema

## Classes modelo

A classe base do projeto será a classe Empresa.java, esta classe define quem será o cliente atual do sistema. Nesse exemplo ela está bem simples, apenas com os campos id, ativo, nome, cnpj, endereco (sendo String mesmo) mas dependendo de cada necessidade ela pode ser incrementada.


