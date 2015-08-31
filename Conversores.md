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
O funcionamento desse conversor se dá da seguinte maneira, cada objeto da lista é adicionado ao ViewMap do JSF, com isso ao submeter a página o objeto é recuperado desse Map. Isso torna desnessário consultas extras no banco de dados ou a criação de um conversor para cada entidade.

<h2 id="entity-converter-list">Entity Converter List</h2>

Conversor que se baseia no valor de uma lista, passado por parâmetro, para utilizar esse conversor é necessário adicionar a lista através do `f:atribute`.
O conversor irá buscar o valor do objeto baseado no id da entidade (seguindo a especificação do JPA).
Exemplo de utilização:

```xml
<h:inputHidden value="#{personMB.person}" converter="entityConverterList" >
	<f:attribute name="list" value="#{ personMB.personList}" />
</h:inputHidden>
```

