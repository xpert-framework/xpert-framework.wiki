- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#introdu%C3%A7%C3%A3o)
- [Componente x:restriction](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#componente-xrestriction)
  - [Atributos](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#atributos)
  - [Tipos possíves de restrição](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#tipos-poss%C3%ADves-de-restri%C3%A7%C3%A3o)
  - [Utilização](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#utiliza%C3%A7%C3%A3o)
  - [Utilização de valores que não sejam String](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#utiliza%C3%A7%C3%A3o-de-valores-que-n%C3%A3o-sejam-string)
  - [Utilização com o valores java.math.BigDecimal](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#utiliza%C3%A7%C3%A3o-com-o-valores-javamathbigdecimal)
  - [Restrições "null" e "notnull"](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#restri%C3%A7%C3%B5es-null-e-notnull)
  - [Restrição "memberof" e "notmemberof"](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#restri%C3%A7%C3%A3o-memberof-e-notmemberof)
  - [Convertendo os valores usando "castAs"](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#convertendo-os-valores-usando-castas)
- [Componente x:restrictionCollector](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#componente-xrestrictioncollector)
  - [Atributos](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#atributos-1)
  - [Ordenação das restrições](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#ordena%C3%A7%C3%A3o-das-restri%C3%A7%C3%B5es)
  - [Utilização](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#utiliza%C3%A7%C3%A3o-1)
- [Exemplos](https://github.com/xpert-framework/xpert-framework/wiki/RestrictionCollector#exemplos)


## Introdução

**RestritionCollector** é um componente para adicionar restrições em Listas e em `LazyDataModel`. Esse componente facilita a customização de filtros e permite se fácil a implementação de filtros que sejam fora coluna da tabela do primefaces.

Outra vantagem é que para criar consultas mais genéricas ele reduz a necessidade de se criar muitos VOs (Value Object).

Existem 2 componentes para isso  o `x:restriction` e `x:restrictionCollector`.

**x:restriction**

Usado para definir a restrição, nele pode ser configurado o nome da propriedade e outros parâmetros.

```xml
<p:inputText>  
    <x:restriction property="name" type="like" />  
</p:inputText>   
```

**x:restrictionCollector**

Este componente é um ActionListener, ele define quem receberá as restrições.

```xml
<p:commandButton value="Filter" >  
    <x:restrictionCollector addTo="#{mb.lazyDataModel}" />  
</p:commandButton>  
```

## Componente x:restriction

Esse componente indica quais serão os filtros de entrada que serão enviados para o `LazyDataModel` ou para a lista em questão.

### Atributos

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
addTo | | `LazyDataModelImpl` ou `List<Restriction>` ou `Restrictions` | Este atributo define quem receberá a restrição quando esta for submetida
property | | String | Define a propriedade a ser usada na `Restriction`, essa propriedade deve ser um nome que exista para qua a consulta seja feita através do JPA. No LazyDataModel ao usar `JoinBuilder` deve-se usar o alias dele na propriedade, exemplo `new JoinBUilder("p")`, deve-ser usar `property="p.nome"`.
type | eq | String | Tipo de restrição a ser usada. Abaixo segue os possíveis tipos. Os tipos possíveis são `eq`, `ne`, `gt`, `lt`, `gte`, `lte`, `like`, `notlike`, `in`, `notin`, `null`, `notnull` e `memberof`. O valor padrão é `eq`
ilike | true | Boolean | Define se nas consultas usando "like" o "ilike" deve ser usado, ou seja, se deve-se desprezar se a String é caixa alta ou caixa baixa
likeType | both | String | Define o tipo de "like" a ser usado. Os possívels valores são: `begin` (que comece com), `end` (que termine com) e `both` (que comece ou termine com)
temporalType | | String | Define o `TemporalType` a ser usado pela query do JPA. Os valores possíveis são: `date`, `time` e `timestamp`
castAs | | String | Define para qual tipo que deve ser feito o "cast" na query. Esse tipo deve ser um dos tipos definidos no hibernate

### Tipos possíves de restrição

Tipo| RestrictionType | Descrição
----------|-----------|-------|
eq | EQUALS |  Igual a
ne | NOT_EQUALS |  Diferente de
gt | GREATER_THAN |  Maior que
lt | LESS_THAN |  Menor que
gte | GREATER_EQUALS_THAN | Maior ou igual a  
lte | LESS_EQUALS_THAN |  Menor ou igual a
like | LIKE |  Que contenha
notlike | NOT_LIKE |  Que não contenha
in | IN |  que estejam contidos em
notin | NOT_IN |  que não estejam contidos em
null | NULL |  Que seja null
notnull | NOT_NULL |  Que não seja null
empty | EMPTY |  Que seja vazio
notempty  | NOT_EMPTY |  Que não seja vazio
memberof | MEMBER_OF |  Membro de (usado para coleções usando a cláuslua "member of")
notmemberof | NOT_MEMBER_OF |  Não é membro de (usado para coleções usando a cláuslua "not member of")

Mais informações sobres as Restrictions podem ser encontradas na [seção de Restrictions](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions)

### Utilização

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

### Utilização de valores que não sejam String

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
<h:selectManyCheckbox  converter="omnifaces.GenericEnumConverter" >  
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
Enum* | javax.faces.Enum
Number | javax.faces.Number

\* A conversão de enum com listas não funciona com o conversor padrão do JSF, para ele recomenda-se usar o `omnifaces.GenericEnumConverter` o omnifaces. 

Mais informações aqui: https://docs.oracle.com/javaee/7/tutorial/jsf-page-core001.htm       


### Utilização com o valores java.math.BigDecimal

Para se utilizar o `x:restriction` com o valores `java.math.BigDecimal`, deve-se utilizar o `f:convertNumber`, mas como não é necessário definir o value do "input" o JSF não sabe para qual tipo deve ser convertido e isso pode gerar conversões inesperadas como `java.lang.Long`.

Utilizar o converter `javax.faces.BigDecimal` também não resolve o problema pois ele não faz a conversão considerando o Locale, sendo assim para forçar que seja BigDecimal, basta acrescentar o atributo "value" como mostrado abaixo:

```xml
<x:inputNumber value="#{salary}">  
    <x:restriction property="salary" />  
</x:inputNumber> 
```

Nesse exemplo acima a expressão `#{salary}` não precisa existir o JSF jogará no escopo de requisição.

Exemplo usando uma faixa de salário, maior que "x" e menor que "y":

```xml
<h:outputLabel value="Salary:" />
<h:panelGrid columns="3" >
	<x:inputNumber value="#{salaryBegin}">
		<x:restriction property="salary" type="gte"  />
	</x:inputNumber>
	até
	<x:inputNumber value="#{salaryEnd}">
		<x:restriction property="salary" type="lte"  />
	</x:inputNumber>
</h:panelGrid>
```


### Restrições "null" e "notnull"

Esses dois tipos de restrição o `null` e o `notnull` devem ser vinculados a valores booleanos, como mostrado abaixo:

```xml
<h:outputLabel value="Possui Salário:" />
<h:selectOneMenu converter="javax.faces.Boolean" >
	<x:restriction property="salary" type="notnull" />
	<f:selectItem itemLabel="Todos"/>
	<f:selectItem itemLabel="Sim" itemValue="true"/>
	<f:selectItem itemLabel="Não" itemValue="false"/>
</h:selectOneMenu>
```

Lembrando que a seguinte regra será obedecida, um `notnull == false` é equivalente a um `null == true` e vice-versa.

Como se tratam de valores booleanos, o `#{booleanSelectItens}` pode ser utilizado para renderizar o true e false:

```xml
<h:outputLabel value="Possui Salário:" />
<h:selectOneMenu converter="javax.faces.Boolean" >
	<x:restriction property="salary" type="notnull" />
	<f:selectItem itemLabel="Todos"/>
	<f:selectItems value="#{booleanSelectItens}" />
</h:selectOneMenu>
```

### Restrição "memberof" e "notmemberof"

O tipo `menberof` é útil para quando se utiliza coleções. Exemplo considerando que a classe `Person.java` possua uma lista (`@ManyToMany`) de `Permission.java`, entao para saber se dentro dessa coleção de permissões possui alguma específica pode-se usar esse tipo.

Um detalhe em especial é que para se usar um memberof deve-se usar algum alias no objeto, pois o hibernate (testado na versão 4) não reconhece a propriedade. Para setar o alias do objeto deve-se indicar o JoinBuilder, como mostrado abaixo:

```java
dataModel = new LazyDataModelImpl("p.name", personDAO);
dataModel.setJoinBuilder(new JoinBuilder("p"));
```

Para usar a restrição:

```xml
<h:outputLabel value="Permission:" />
<h:selectOneMenu converter="entityConverter" >
	<x:restriction property="p.permissions" type="memberof" />
	<f:selectItem itemLabel=""/>
	<f:selectItems value="#{findAllBean.get(classMB.permission)}" 
				   var="permission"
				   itemLabel="#{permission}"/>
</h:selectOneMenu>
```

### Convertendo os valores usando "castAs"

Para forçar um "cast" na propriedade, pode-se utilizar o atributo `castAs`. No exemplo abaixo, considerando que a propriedade `code` é do tipo `Long`, então para se fazer uma consulta "like" nela é necessário o cast:

```xml
<h:outputLabel value="Code:" />
<p:inputText>
	<x:restriction property="code" castAs="string" type="like"  />
</p:inputText>
```


## Componente x:restrictionCollector

O Componente `x:restrictionCollector` adiciona um ActionListener `javax.faces.event.ActionListener`, nele é possível definir quem vai receber as restrições que foram definidas no `<x:restriction>`.

### Atributos

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
addTo | | `LazyDataModelImpl` ou `List<Restriction>` ou `Restrictions` | Este atributo define quem receberá a restrição quando esta for submetida
debug | false | Boolean | Ao definir a opção `debug="true"` o componente irá gerar logs das restrições que estão sendo adicionadas e querys geradas. Útil para o desenvolvedor saber o que está acontecendo.

### Ordenação das restrições

A ordenação das restrições será conforme sua posição no XHTML (considerando a leitura de cima para baixo). Assim, se na tela view primeiro o "codigo", depois "nome", na query gerada essa mesma ordem será considerada (`where codigo = ? and nome = ?`).

Então caso exista algum índice no banco de dados que utilize essa ordem no "where" deve-se atentar para ordem na view.

### Utilização

Ele deve ser adicionado a algum componente que aceite `ActionListener` como `commandButton`, ou `commandLink`:

```xml
<p:commandButton value="Filter" process="@form" update="@form"  >  
   <x:restrictionCollector addTo="#{restrictionComponentMB.dataModelPersonWithJoin}"  />  
</p:commandButton>  
```

## Exemplos

Nesse exemplo será utilizado uma entidade `Person.java` e o managed bean `RestrictionComponentMB.java` (que possue apenas um `LazyDataModelImpl`):

**Person.java**

```java
@Entity  
public class Person implements Serializable {  
  
    @Id  
    @GeneratedValue(strategy = GenerationType.AUTO)  
    private Long id;  
  
    @NotNull
    private Long code;  
  
    @NotBlank  
    private String name;  

    private BigDecimal salary;  
  
    @NotNull  
    @Temporal(TemporalType.DATE)  
    private Date birthday;  
  
    @NotNull  
    @Enumerated(EnumType.STRING)  
    private Status status;  
  
    @NotNull  
    @ManyToOne(fetch = FetchType.LAZY)  
    private Group group;  
  
    //getters and setters  
}  

```

**RestrictionComponentMB.java**

```java
@ManagedBean  
@ViewScoped  
public class RestrictionComponentMB implements Serializable {  
  
    @EJB  
    private PersonDAO personDAO;  
    private LazyDataModelImpl<Person> dataModelPerson;    
  
    @PostConstruct  
    public void init() {  
  
        //data model simple  
        dataModelPerson = new LazyDataModelImpl("name", personDAO);    
    }  
  
    //getters and setters       
}  
```

**XHTML - Exemplo 1**

Nesse exemplo serão colocados 2 filtros:

1. "code" que será um `p:inputMask`, como no modelo ele é um `java.lang.Long`, será necessário adicionar o converter `javax.faces.Long`
1. "name" que será um simples `p:inputText` com o tipo de restrição `like`

Nesse exemplo a tela gerada será algo parecido com:

[[images/restriction-collector-example-1.png]]

Código-Fonte:


```xml
<h:form id="formSimpleExample">  
  
    <p:messages/>  
    <h:panelGrid columns="2">  
  
        <h:outputLabel value="Code:"/>  
        <p:inputMask mask="9?9999" converter="javax.faces.Long" >  
            <x:restriction property="code" />  
        </p:inputMask>  
  
        <h:outputLabel value="Name:"/>  
        <p:inputText>  
            <x:restriction property="name" type="like"  />  
        </p:inputText>  
  
    </h:panelGrid>  
  
    <p:commandButton value="Filter" icon="ui-icon-search" process="@form" update="@form"  >  
        <x:restrictionCollector addTo="#{restrictionComponentMB.dataModelPerson}"  />  
    </p:commandButton>  
  
    <p:dataTable paginator="true" rows="5" paginatorPosition="bottom"  
                 var="person"  
                 currentPageReportTemplate="#{restrictionComponentMB.dataModelPerson.currentPageReportTemplate}"  
                 paginatorTemplate="#{restrictionComponentMB.dataModelPerson.paginatorTemplate}"  
                 value="#{restrictionComponentMB.dataModelPerson}" lazy="true" >  
        <p:column headerText="#{msg['person.code']}" sortBy="#{person.code}" >  
            <h:outputText value=""/>  
        </p:column>  
        <p:column headerText="#{msg['person.name']}" sortBy="#{person.name}" >  
            <h:outputText value="#{person.name}"/>  
        </p:column>  
    </p:dataTable>  
  
</h:form>  
```

**XHTML - Exemplo 2**

Nesse exemplo serão colocados um filtro para "status" e dois filtros de data de nascimento (pessoas que nasceram entre "filtro 1" e "filtro 2"):

1. "status" que será um `h:selectManyCheckbox ` com o tipo de restrição `in` , como no modelo é um `enum` então deve-se utilizar um conversor apropriado, que nesse caso será o `omnifaces.GenericEnumConverter` do framework `omnifaces`
1. "birthday" que será um `p:calendar` com o tipo de restrição `gte` (maior ou igual a)
1. "birthday" que será um `p:calendar` com o tipo de restrição `lte` (menor ou igual a)

Nesse exemplo a tela gerada será algo parecido com:

[[images/restriction-collector-example-2.png]]

Código-Fonte:

```xml
<h:form>  
    <x:modalMessages/>  
  
    <h:panelGrid columns="2" >  
  
        <h:outputLabel value="Status:"/>  
        <h:selectManyCheckbox  converter="omnifaces.GenericEnumConverter" required="true" requiredMessage="Status is required" >  
            <x:restriction property="status" type="in"  />  
            <f:selectItems value="#{findAllBean.get(classMB.status)}"   
                           var="status"  
                           itemLabel="#{status}"/>  
        </h:selectManyCheckbox>  
  
        <h:outputLabel value="Birthday:"/>  
        <h:panelGrid columns="3">  
            <p:calendar value="#{restrictionComponentMB.personVO.birthdayBegin}">  
                <x:restriction property="birthday" type="gte" />  
            </p:calendar>  
            to  
            <p:calendar value="#{restrictionComponentMB.personVO.birthdayEnd}">  
                <x:restriction property="birthday" type="lte"  />  
            </p:calendar>  
        </h:panelGrid>  
  
    </h:panelGrid>  
  
    <p:commandButton value="Filter" icon="ui-icon-search"  process="@form" update="@form" >  
        <x:restrictionCollector addTo="#{restrictionComponentMB.dataModelPerson}"   />  
    </p:commandButton>   
  
    <p:dataTable paginator="true" rows="5" paginatorPosition="bottom"  
                 var="person"  
                 currentPageReportTemplate="#{restrictionComponentMB.dataModelPerson.currentPageReportTemplate}"  
                 paginatorTemplate="#{restrictionComponentMB.dataModelPerson.paginatorTemplate}"  
                 value="#{restrictionComponentMB.dataModelPerson}" lazy="true" >  
        <p:column headerText="Nome" sortBy=""  
                  >  
            <h:outputText value="#{person.name}"/>  
        </p:column>  
        <p:column headerText="#{msg['person.birthday']}" sortBy="#{person.birthday}" >  
            <h:outputText value="">  
                <f:convertDateTime />  
            </h:outputText>  
        </p:column>  
        <p:column headerText="Status" sortBy="#{person.status}"  >  
            <h:outputText value="#{person.status}"/>  
        </p:column>  
    </p:dataTable>  
  
</h:form>
```