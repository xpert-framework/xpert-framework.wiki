Esses dois componentes servem para exibir o cpf (cadastro de pessoa física) e cnpj (cadastro nacional de pessoa jurídica) a vantagem é que eles já usam os conversores `cpfConverter` e `cnpjConverter`, os validadores `cpfValidator` e `cnpjValidator` e ainda inserem a máscara no input.

**Atributos**

Possui basicamente os mesmos atribustos de um inputMask (primefaces).

**Utilização**

CPF:

```xml
<x:cpf value="#{pessoaMB.pessoaFisica.cpf}" />
```

CNPJ:

```xml
<x:cnpj value="#{pessoaMB.pessoaJuridica.cnpj}" />
```