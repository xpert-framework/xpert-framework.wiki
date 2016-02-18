**RestritionCollector** é um componente para adicionar restrições em Listas e em `LazyDataModel`. Esse componente facilita a customização de filtros e permite se fácil a implementação de filtros que sejam fora coluna da tabela do primefaces.

Existem 2 componentes para isso  o `x:restriction` e `x:restrictionCollector`

### Componente x:restriction

Esse componente indica quais serão os filtros de entrada que serão enviados para o `LazyDataModel` ou para a lista em questão.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
addTo | | `LazyDataModelImpl` ou `List<Restriction>` ou `Restrictions` | Este atributo define quem receberá a restrição quando esta for submetida
property | | String | Define a propriedade a ser usada na `Restriction`, essa propriedade deve ser um nome que exista para qua a consulta seja feita através do JPA
type | eq | String | Tipo de restrição a ser usada. Abaixo segue os possíveis tipos.
ilike | true | Boolean | Define se nas consultas usando "like" o "ilike" deve ser usado, ou seja, se deve-se desprezar se a String é caixa alta ou caixa baixa
likeType | both | String | Define o tipo de "like" a ser usado. Os possívels valores são: **"begin"** (que comece com), **"end"** (que termine com) e **"both"** (que comece ou termine com)
temporalType | | String | Define o `TemporalType` a ser usado pela query do JPA. Os valores possíveis são: **"date"**, **"time"** e **"timestamp"**


**Utilização**

Usando com um `p:inputText`

```xml
<p:inputText>  
    <x:restriction property="name" />  
</p:inputText> 
```

Definindo o tipo de restrição (por padrão a restrição é "eq")

```xml
<p:inputText>  
    <x:restriction property="name" type="like" />  
</p:inputText> 
```

Utilizando em um **combobox**:

```xml
<h:selectOneMenu converter="entityConverter"   >  
   <x:restriction property="group" />  
   <f:selectItem itemLabel="#{xmsg['select']}" />  
   <f:selectItems value="#{findAllBean.get(classMB.group)}" var="group"  itemLabel="#{group}"/>  
</h:selectOneMenu>   
```

Nesse caso acima foi necessário utilizar o `entityConverter` para que seja feita a conversão para objeto.

**Utilização de valores que não sejam String**

Como não é necessário indicar o atributo value no input, a conversão padrão será para String, para que se realiza a conversão para outros tipos, deve-se indicar o `converter`, como mostrado abaixo:

Conversão para `java.lang.Long`:

```xml
<h:outputLabel value="Code:"/>  
<p:inputMask mask="9?9999" converter="javax.faces.Long" >  
    <x:restriction property="code" />  
</p:inputMask>  
```

Conversão para `java.lang.Boolean` (a expressão do xpert `#{booleanSelectItens}` retorna uma lista de `SelectItens` com os booleanos):

```xml
<h:selectOneMenu converter="javax.faces.Boolean" >  
  <x:restriction property="active"  />  
  <f:selectItem itemLabel="Todos"/>  
  <f:selectItems value="#{booleanSelectItens}" />  
</h:selectOneMenu> 
```

Conversão para `enum` (usando o `omnifaces.GenericEnumConverter` do omnifaces):

```xml
<h:selectManyCheckbox  converter="omnifaces.GenericEnumConverter" required="true" requiredMessage="Status is required" >  
	<x:restriction property="status" type="in"  />  
	<f:selectItems value="#{findAllBean.get(classMB.status)}"  var="status" itemLabel="#{status}"/>  
</h:selectManyCheckbox>  
```

O JSF possui alguns conversores pré-definidos, segue a lista:

Tipo | Nome do Converter
-----|-----------------
BigDecimal | javax.faces.BigDecimal          
BigInteger | javax.faces.BigInteger          
Boolean and boolean | javax.faces.Boolean          
Byte and byte | javax.faces.Byte          
Character and char | javax.faces.Character          
Double and double | javax.faces.Double          
Float and float | javax.faces.Float          
Integer and int | javax.faces.Integer          
Long and long | javax.faces.Long          
Short and short | javax.faces.Short   

Mais informações aqui: https://docs.oracle.com/javaee/7/tutorial/jsf-page-core001.htm       

**Utilização com o valores java.math.BigDecimal**

Para se utilizar o `x:restriction` com o valores `java.math.BigDecimal`, deve-se utilizar o `f:convertNumber`, mas como não é necessário definir o value do "input" o JSF não sabe para qual tipo deve ser convertido e isso pode gerar conversões inesperadas como `java.lang.Long`. Utilizar o converter `javax.faces.BigDecimal` também não resolve o problema pois ele não faz a conversão considerando o Locale, sendo assim para forçar que seja BigDecimal, basta acrescentar o atributo "value" como mostrado abaixo:

```xml
<x:inputNumber value="#{salary}">  
    <x:restriction property="salary" />  
</x:inputNumber> 
```

Nesse exemplo acima a expressão `#{salary}` não precisa existir o JSF jogará no escopo de requisição.

### Componente x:restrictionCollector

O Componente `x:restrictionCollector` adiciona um ActionListener `javax.faces.event.ActionListener`, nele é possível definir quem vai receber as restrições que foram definidas no `<x:restriction>`.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
addTo | | `LazyDataModelImpl` ou `List<Restriction>` ou `Restrictions` | Este atributo define quem receberá a restrição quando esta for submetida
debug | false | Boolean | Ao definir a opção `debug="true"` o componente irá gerar logs das restrições que estão sendo adicionadas e querys geradas. Útil para o desenvolvedor saber o que está acontecendo.

**Utilização**

Ele deve ser adicionado a algum componente que aceite `ActionListener` como `commandButton`, ou `commandLink`:

```xml
<p:commandButton value="Filter" process="@form" update="@form"  >  
   <x:restrictionCollector addTo="#{restrictionComponentMB.dataModelPersonWithJoin}"  />  
</p:commandButton>  
```

