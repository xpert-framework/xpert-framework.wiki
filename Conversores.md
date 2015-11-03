- [Entity Converter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#entity-converter)
- [Entity Converter List](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#entity-converter-list)
- [CPF Converter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#cpf-converter)
- [CNPJ Converter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#cnpj-converter)
- [YesNoConverter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#yesnoconverter)
- [ActiveInactiveConverter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#activeinactiveconverter)

<h2 id="entity-converter">Entity Converter</h2>

Esse é um conversor genérico para entidades JPA, seguindo sua especificação. A conversão não limita apenas a essas entidades, sendo possível converter outros objetos, onde seja criado algum identificador e seu atributo/método seja anotado com `@ConverterId` do pacote `com.xpert.faces.conversion.ConverterId`.

É importante destacar que para seu funcionamento a classe deve possuir seu devido método equals sendo feito pelo identificador da entidade.

Abaixo um exemplo de sua utilização:

```xml
<h:selectOneMenu value="#{bean.group}" converter="entityConverter" > 
   <f:selectItems value="#{bean.groups}" var="group"
                  itemLabel="#{group.description}" />  
</h:selectOneMenu>  
```
O funcionamento desse conversor se dá da seguinte maneira, cada objeto da lista é adicionado ao `ViewMap` do JSF, com isso ao submeter a página o objeto é recuperado desse Map. Isso torna desnessário consultas extras no banco de dados ou a criação de um conversor para cada entidade.

**Sobescrita do método equals**

Como se tratam de entidades é importante que o método `equals` seja sobescrito, de maneira que seja comparado o `id` da entidade. Geralmente as IDEs já possuem ferramentas que facilitam essa geração.

Abaixo segue um exemplo de método equals gerado pela IDE Netbeans:

```java
@Override
public boolean equals(Object obj) {
	if (obj == null) {
		return false;
	}
	if (getClass() != obj.getClass()) {
		return false;
	}
	final Person other = (Person) obj;
	if (this.id != other.id && (this.id == null || !this.id.equals(other.id))) {
		return false;
	}
	return true;
}
```

Observação importante: Caso você tenha que lidar com objetos de id (`@Id`) nulos, faça o tratamento adequado no equals.


<h2 id="entity-converter-list">Entity Converter List</h2>

Conversor que se baseia no valor de uma lista, passado por parâmetro, para utilizar esse conversor é necessário adicionar a lista através do `f:atribute`.
O conversor irá buscar o valor do objeto baseado no id da entidade (seguindo a especificação do JPA).
Exemplo de utilização:

```xml
<h:inputHidden value="#{personMB.person}" converter="entityConverterList" >
	<f:attribute name="list" value="#{personMB.personList}" />
</h:inputHidden>
```

Assim como no `entityConverter` é importante a sobrescrita do método `equals` da entidade, comparando pelo `id`.

<h2 id="cpf-converter">CPF Converter</h2>

Conversor que remove os caracteres especiais(`-`,`.`) do campo e coloca a máscara do CPF.
Exibir CPF com a máscara:
```xml
<h:outputText value="#{bean.entity.cpf}" converter="cpfConverter"   />  
```
Exibir CPF com a máscara e submeter sem a máscara (apenas números):
```xml
<h:inputText value="#{bean.entity.cpf}" converter="cpfConverter"   />  
```

<h2 id="cnpj-converter">CNPJ Converter</h2>
Conversor que remove os caracteres especiais(`-`,`.`,`/`) do campo e coloca a máscara do CNPJ.
Exibir CNPJ com a máscara:
```xml
<h:outputText value="#{bean.entity.cnpj}" converter="cnpjConverter"   />  
```
Exibir CNPJ com a máscara e submeter sem a máscara (apenas números):
```xml
<h:inputText value="#{bean.entity.cnpj}" converter="cnpjConverter"   />  
```
<h2 id="yes-no-converter">YesNoConverter</h2>

Converte valores booleans nas Strings "Sim"(`true`) ou "Não"(`false`), sendo internacionalizado:
```xml
<h:outputText value="#{bean.entity.booleanValue}" converter="yesNoConverter"   />  
```

<h2 id="active-inactive-converter">ActiveInactiveConverter</h2>

Converte valores booleans nas Strings "Ativo"(`true`) ou "Inativo"(`false`), sendo internacionalizado:
```xml
<h:outputText value="#{bean.entity.booleanValue}" converter="activeInactiveConverter"   />  
```
