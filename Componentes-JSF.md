- [BooleanSelectItens](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#booleanselectitens)
- [Confirmation](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#confirmation)
- [CPF e CNPJ](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#cpf-e-cnpj)
- [DataTableActions](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#datatableactions)
- [DataTableExporter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#datatableexporter)
- [DateFilter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#datefilter)
- [Download](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#download)
- [FilterOnEnter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#filter-on-enter)
- [Find All Bean](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#find-all-bean)
- [Group](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#group)
- [Initializer](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#initializer)
- [InputNumber](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#input-number)
- [Legends](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#legends)
- [Mask](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#mask)
- [Modal Messages](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#modal-messages)
- [PDFPrinter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#pdfprinter)
- [RestorableFilter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#restorablefilter)
- [Spread Checkbox/Radio](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#spread-checkboxradio)
- [Sum, Avg, Min e Max](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#sum-avg-min-e-max)

<h2 id="bool-select-itens">BooleanSelectItens</h2>
Esse managed bean é um útilitário para se recuperar os valores boleanos quando necessários em uma página.

**BooleanSelectItens**

Acessível a través da EL `#{booleanSelectItens}` Exibe apenas as opções true ou false:
```xml
<h:selectOneRadio>
    <f:selectItems value="#{booleanSelectItens}"/>
</h:selectOneRadio>
```

**BooleanSelectItensEmptyOption**

Acessível a través da EL `#{booleanSelectItensEmptyOption}` Exibe as opções true, false e uma opção vazia, ela é muito útil para se carregar as opções de um filtro da coluna do primefaces:
```xml
<p:column headerText="Boolean Value" sortBy="#{object.booleanValue}"
                  filterBy="#{object.booleanValue}" 
                  filterOptions="#{booleanSelectItensEmptyOption}">
    <h:outputText value="#{object.booleanValue}" converter ="yesNoConverter" />
</p:column>
```

<h2 id="confirmation">Confirmation</h2>
Componente para exibir uma confirmação da ação feita a partir de um `commandButton` ou `commandLink`. Sua idéia é semelhante a de um “confirm” do javascript, porém integrado com os componentes command ajax e não ajax.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
**message**| Confirma? | String | Define a mensagem a ser exibida de confirmação (o valor padrão é internacionalizado)
**confirmLabel**| Sim | String | Define a valor do botão de confirmação.
**cancelLabel**| Não | String | Define o valor do botão da não confirmação

Utilização
Usando commandButton do JSF com ajax:
```xml
<h:commandButton value="Submit" >  
   <f:ajax render="@form" execute="@form"/>  
   <x:confirmation/>  
</h:commandButton>  
```
Usando commandButton do Primefaces e definindo uma mensagem customizada:
```xml
<p:commandButton process="@form" update="@form" value="Submit (With custom message)" >  
    <x:confirmation message="Are you sure?" confirmLabel="Of course" cancelLabel="No way"/>  
</p:commandButton>  
```
Ao se utilizar o `commandLink` do primefaces, devido ao seu comportamento não é possível utilizar o confirmation. Pelos testes realizados, quando se adiciona algum componente a ele, além do confirmation, então o confirmation é renderizado.

<h2 id="cpf-cnpj">CPF e CNPJ</h2>
Esses dois componentes servem para exibir o cpf (cadastro de pessoa física) e cnpj (cadastro nacional de pessoa jurídica) a vantagem é que eles já usam os conversores cpfConverter e cnpjConverter, os validadores cpfValidator e cnpjValidator e ainda inserem a máscara no input.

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

<h2 id="data-table-actions">DataTableActions</h2>

O **DataTableActions** é um componente para ações genéricas do dataTable.

[[images/componentes-datatableactions.png]]
  
Esse componente adiona as seguintes funcionalidades para uma tabela:
* Atualizar 
* Limpar Fitros
* Exportação (Excel, PDF e CSV)
A exportação é feita através do componte `x:dataTableExporter`, que por sua vez utiliza o **primefaces** e o **primefaces-extensions**, como já foi descrito anteriormente.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
target | | String | Id do dataTable que será exportada.
fileName | | String | Nome do arquivo que será gerado na exportação
export | true | boolean	| Indica se deve ser renderizado a opção de Exportar
options	| true | boolean | Indica se deve ser renderezado a parte de “opções”
widgetVar | | String | Indica o widgetVar da tabela que as ações serão aplicadas

**Exemplo de Utilização**

```xml
<x:dataTableActions target=":formListPessoa:dataTablePerson" fileName="export_person"
                                  widgetVar="widgetTablePerson" />

<p:dataTable id="dataTablePerson" widgetVar="widgetTablePerson" >
   ....
</p:dataTable>
```

<h2 id="datatable-exporter">DataTableExporter</h2>

O **DataTableExporter** é um component para exportação de dados do dataTable.

[[images/componentes-datatableexporter.png]]
 
Ele utiliza o componente `p:dataExporter` (primefaces) e o componente `pe:exporter` (primefaces-extensions).
Por conta de usar o primafaces-extensions, este se torna uma dependência obrigatória, caso queira utilizar esse componente.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
target | | String | Id do dataTable que será exportada.
fileName | | String | Nome do arquivo que será gerado na exportação
fontSize | 7 | Integer | Tamanho da fonte dos arquivos gerados
landscape | true | boolean | Indica se deve ser utilizado a orientação paisagem, false indica se é em retrato

**Exemplo de Utilização**

```xml
<x:dataTableExporter target=":formListPessoa:dataTablePerson" fileName="export_person" />

<p:dataTable id="dataTablePerson" >
   ....
</p:dataTable>
```

**Facet “header” para definir o cabeçalho da coluna**

É importante mencionar que os componentes exporter consideram o cabeçalho da tabela como sendo o `f:facet` “header”, sendo assim, mesmo definindo o atributo `headerText` no column, na exportação ao cabeçalho pode não aparecer.
Exemplo de uso do facet:
```xml
<p:column headerText="Name">
         <f:facet name="header" >
 <h:outputText value="Name" />
         </f:facet>
         <h:outputText value="#{person.name}"/>
</p:column>
```
 
**Exportação de atributos LAZY em dataTable paginado**

Quando se utiliza o `x:initializer` na tabela, ele irá carregar o objeto na página, porém quando exporta uma tabela (paginada) o initializer não agiu ainda nas páginas não carregadas, com isso um `LazyInitializationException` pode ser lançado.

Para evitar esse problema o ideal é que esses dados já venham carregados na listagem, via join fetch (JPQL/HQL) por exemplo. No caso de um AbstractBaseBean isso pode ser resolvido sobrescrevendo o método `getDataModelJoinBuilder`,  como mostrado abaixo.
Na tabela abaixo, o atributo person.profile, possui o initializer:

```xml
<p:dataTable id="dataTablePerson" var="person" value="#{personMB.dataModel}" >
	<p:column headerText="Name">
                        <f:facet name="header" >
			<h:outputText value="Name" />
		</f:facet>
		<h:outputText value="#{person.name}"/>
	</p:column>
	<p:column>
             <f:facet name="header" >
			<h:outputText value="Profile" />
		</f:facet>
		<h:outputText value="#{person.profile.name}">
			<x:initializer/>
		</h:outputText>
	</p:column>
</p:dataTable>
```
No _PersonMB_ a sobrescrita do `getDataModelJoinBuilder`:
```java
public class PersonMB extends AbstractBaseBean<Person> implements Serializable {

   (...)

    @Override
    public String getDataModelOrder() {
        return "p.nome";
    }   
    @Override
    public JoinBuilder getDataModelJoinBuilder() {
        return new JoinBuilder("p")
                .leftJoinFetch("p.profile", "pf");
    }
}
```

**Exportação de colunas que possuem um x:dateFilter**

Quando o dataTable possui o componente `x:dataFilter`, ao exportar o primefaces/primefaces-extensions vai reconhecer um componente UIpanel na tabela, esse componente será escrito, ou ainda será desprezado e escrito vazio. Com isso o cabeçalho da coluna pode apresentar um valor não esperado.

Para solucionar esse problema um pequeno “hack” que pode ser feito, é colocar a coluna que possui o dataFilter, como `exportable="false"`  e criar uma nova coluna com `style="display: none"`, assim essa coluna não será exibida na tela, mas sairá na exportação, como no exemplo mostrado abaixo:

```xml
<p:column exportable="false">
	<f:facet name="header" >
		<h:outputText value="Birthday" />
		<x:dateFilter/>
	</f:facet>
	<h:outputText value="#{person.birthday}"/>
</p:column>
<!-- coluna falsa-->
<p:column style="display: none;">
	<f:facet name="header" >
		<h:outputText value="Birthday" />
	</f:facet>
	<h:outputText value="#{person.birthday}"/>
</p:column>
```

**Logomarca padrão na geração da exportação**

Para adicionar uma logomarca no arquivo PDF gerado na exportação, basta ter um arquivo chamado logo (png ou jpg), dentro da pasta images, dessa forma: 

`{páginas web}/images/logo.png`

## DateFilter

Filtro de datas para o `LazyDataModelImpl`.

[[images/componentes-datefilter.png]]
 
Este component facilita o uso de filtros com campos de data no dataTable que utilize o `LazyDataModelImpl`. 
Esse componente renderiza 2 componentes calendar do primefaces, um sendo a data inicial da consulta e outro sendo a data final. Ele funciona por causa do `RestrictionType` "DATA_TABLE_FILTER" e tem um tratamento diferenciado, ao selecionar a data de início da consulta é a adicionado a restrição "GREATER_EQUALS_THAN" e ao se selecionar a data final é adicionado a restrição "LESS_EQUALS_THAN".

Para ser renderizado ele deve ser definido no facet “header” do componente “column”.

**Utilização**

```xml
<p:column sortBy="#{object.date}"
          filterBy="#{object.date}" style="text-align: center;">
    <f:facet name="header">
        Date Field
        <x:dateFilter/>
    </f:facet>
    <h:outputText value="#{object.date}"/>
</p:column>
```
  
## Download

Componente para bloquear a tela e adicionar eventos quando a requisição for o download de algum arquivo. Ele pode ser utilizado com `commandButton`, `commandLink `do JSF ou Primefaces. Sendo para o primefaces assim como o componente confirmation o commandLink apresenta um comportamento diferente.
Para gerar o download deve ser chamado o método `FacesUtils.download()`.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
showModal | true | Boolean | Define a tela deve ser bloqueada enquanto a requisição é completa
message	| Carregando | String | Define a mensagem a ser exibida enquanto a tela é bloqueada.
onstart	| | String | Javascript a ser executado ao iniciar a requisição
oncomplete | | String |Javascript a ser executado ao finalizar a requisição
Utilização
Usando commandButton do JSF:
```xml
<h:commandButton action="#{downloadMB.download}" value="Download">  
    <x:download/>  
</h:commandButton>  
```
Classe `DownloadMB.java`:
```java
public class DownloadMB {
    
    public void download() throws IOException, InterruptedException {
        String fileContent = "This is xpert-framework";
        //wait 5s
        Thread.sleep(5000);
        FacesUtils.download(fileContent.getBytes(), "text/plain", "file.txt");
    }
}
```
<h2 id="filter-on-enter">Filter On Enter</h2>
Componente para limitar a consulta do componente dataTable do primefaces quando se utiliza a opção `filterBy` da coluna a ser realizada apenas quando se aperta o _Enter_.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
target	| | String | Id da tabela a ser utilizado o filterOnEnter.
selector | | String | Seletor jQuery para retornar as tabelas a serem utilizadas.

**Utilização**

Quando os atributos target e selector não são definidos, por padrão todas as tabelas serão aplicadas a regra.
```xml
<p:dataTable id="dataTablePerson" var="person" value="#{personMB.dataModel}">  
       <p:column headerText="#{msg['person.name']}" sortBy="#{person.name}" 
                 filterBy="#{person.name}">  
            <h:outputText value="#{person.name}"/>  
       </p:column> 
</p:dataTable>  
<x:filterOnEnter/>  
```
<h2>Find All Bean</h2>

Para consultas genéricas o xpert-framework disponibiliza a classe FindAllBean, através dela é possível fazer consultas das entidades mapeadas.
Ele é muito útil por exemplo na geração de código do módulo xpert-maker, onde para os atributos mapeados com `@ManyToOne` ou `@ManyToMany` são criados componentes `h:selectOne`, e eles já são preenchidos do banco de dados.

**Exemplo de implementação**

O exemplo a seguir mostra um ManagedBean do escope de visão, e nele é mapeado a classe _Group_. Ao criar uma classe filha dela é necessário sobrescrever o método `getClassModel`. 
Esse classModel pode ser usado para indicar a ordenação da entidade recuperada, nesse caso group será ordenado pelo atributo description.

```java
@ManagedBean
@ViewScoped
public class FindAllBean extends com.xpert.faces.bean.FindAllBean {

    private static final Map<Class, ClassModel> MODEL = new HashMap<Class, ClassModel>();

    static {
        MODEL.put(Group.class, new ClassModel("description"));
    }

    @Override
    public Map<Class, ClassModel> getClassModel() {
        return MODEL;
    }
}
```

No `classModel` é possível ainda indicar o label a ser utilizado na exibição quando o retorno é uma lista do objeto `SelectItem`. O retorno SelectItem é utilizado por exemplo do atributo `filterOptions` da coluna do dataTable do primefaces.

**Exemplo de utilização**

Pode ser utilizado para preencher combox na tag selectItens:
```xml
<h:selectOneMenu value="#{bean.country}" converter="entityConverter" >  
    <f:selectItems value="#{findAllBean.get(classMB.country)}" var="country" 
                   itemLabel="#{country.name}" />  
</h:selectOneMenu>
```

Pode ser utilizado no `filterOptions` do dataTable do primefaces, sendo que para esse caso deve retornar uma lista de select item e deve-se utilizar o método `getSelect`:

```xml
<p:column headerText="#{msg['person.status']}" sortBy="#{person.status}"
          filterBy="#{person.status}"
          filterOptions="#{findAllBean.getSelect(classMB.status)}">
    <h:outputText value="#{person.status}"/>
</p:column>
```
Muito da geração de código fornecida pelo `xpert-maker` faz referência a esse findAllBean, e ele deve ser considerado apenas como um utilitário genérico, lógicas mais complexas de recuperação de dados não devem ser feitas nele.
 
## Group

O componente **group** foi desenvolvido para que as listas possam ser agrupadas na view sem muita codificação. O objetivo desse componente é agrupar uma determinada lista por algum campo, de maneira que esses valores possam ser acessíveis via expression language.

Esse componente agrupa listas dos tipos que implementam a interface `java.util.List`. Para agrupar uma lista deve-se indicar o campo que indica o agrupamento através do atributo `groupBy`.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
groupBy	| | String | O nome do campo pelo qual a lista será agrupada
value | | Expression Laguage | Indica o valor do componente, o valor deve ser uma Expression Laguage que retorne alguma lista (java.util.List)
var | | String | Nome da variável (request scope) da iteração atual do componente. O objeto gerado pelo var possui 2 atributos, key e value. O atributo key é o valor do objeto pelo qual a lista foi agrupada e value é uma lista resultante desse agrupamento.
itemSortField | | String | Nome do campo de ordenação dos itens de cada iteração do agrupamento
itemSortOrder | ascending | String | Indica a ordenação dos items, deve ser "ascending" ou "descending" o  valor padrão é “ascending”
sortFunction | | MethodExpr | Função personalizada para ordenação
sortField | | String | Nome do campo pelo qual a lista será ordenada
sortOrder | ascending | String | Indica a ordenação do agrupamento, deve ser "ascending" ou "descending" o  valor padrão é “ascending”
itemSortFunction | | MethodExpr	| Função personalizada para ordenação dos itens

**Atributo "var"**

Ao indicar o atributo `var`, a variável criada, possui 2 valores:

- **key** - representa o valor do campo indicado no `groupBy`
- **value** - representa o valor agrupado

**Exemplo de Utilização**

Para os exemplos demonstrados vamos considerar as classes abaixo que irão representar pessoa, cidade, estado e país, essas classes irão representar o modelo a ser agrupado.

`Person.java`
```java
public class Person {

    private String name;
    private City city;
	
    //getters and setters
}
```
`City.java`
```java
public class City {

    private String name;
    private State state;
	
    //getters and setters
}
```
`State.java`
```java
public class State {

    private String name;
    private Country country;

    //getters and setters	
}
```
`Country.java`
```java
public class Country {

    private String name;

   //getters and setters
}
```
**Exemplo 1 - Agrupando uma lista de pessoas por cidade**

Considerando as classe `Person.java`, (que possui name e city) e `City.java` (que possui name), o exemplo abaixo mostra o uma lista de pessoa agrupada por Cidade:

```xml
<x:group value="#{groupComponentMB.people}" var="personGroup"   
         groupBy="city" rowIndexVar="index"  sortField="name"  
         itemSortField="name" itemSortField="descending" >  
    <h:outputText style="font-weight: bold" value="#{index+1} - #{personGroup.key.name}"/>  
    <p:separator/>  
    <p:dataTable value="#{personGroup.value}" var="person" rowIndexVar="indexPerson" >  
        <p:column>  
            <h:outputText value="#{index+1}.#{indexPerson+1}"/>  
        </p:column>  
        <p:column headerText="Name" >  
            <h:outputText value="#{person.name}"/>  
        </p:column> 
    </p:dataTable>  
    <br/>  
</x:group>     
```
Nesse exemplo ao acessar `personGroup.key` vamos obter uma instância de cidade, ou seja a cidade da iteração atual, e ao acessar `personGroup.value` obtemos uma lista de pessoas que pertencem a essa cidade.

O resultado o agrupamento acima, seria algo parecido com o mostrado na imagem abaixo, para cada cidade serão listadas as suas pessoas em um `p:dataTable`, perceba ainda que o atributo itemSortOrder foi definido como descending, assim os items (as pessoas) serão ordenadas de forma descrecente:

[[images/componentes-group-1.png]]

**Exemplo 2 - Agrupando uma lista de pessoas por país e estado** 

Nesse exemplo, serão usados 2 vezes o componente group o primero irá agrupar por país e o segundo irá pegar o resultado do primeiro e agrupar por estado:
```xml
<x:group value="#{groupComponentMB.people}" var="personGroupCountry" 
         groupBy="city.state.country" rowIndexVar="indexCountry" itemSortField="name" >   
    <h:outputText style="font-weight: bold;font-size: 18px;font-size: 15px;" value="#{indexCountry+1} - #{personGroupCountry.key}"/>  	
    <p:separator/>  
    <x:group value="#{personGroupCountry.value}" var="personGroupState" 
             groupBy="city.state" rowIndexVar="indexState"  itemSortField="name">  
        <h:outputText style="font-style: italic;"  value="#{indexCountry+1}.#{indexState+1} - #{personGroupState.key}"/>  
        <p:separator/>  
        <p:dataTable value="#{personGroupState.value}" var="person" rowIndexVar="indexPerson" >
            <p:column>  
                 <h:outputText value="#{indexCountry+1}.#{indexState+1}.#{indexPerson+1}"/>  
            </p:column>  
            <p:column headerText="Name" >  
                 <h:outputText value="#{person.name}"/>  
            </p:column>                  
            <p:column headerText="City" >  
                 <h:outputText value="#{person.city.name}"/>  
	    </p:column>        
        </p:dataTable>  
        <br/>  
    </x:group>  
    <br/>  
</x:group>
```

Nesse exemplo ao acessar `personGroupCountry.key` vamos obter uma instância de país, ou seja o páis da iteração atual, e ao acessar `personGroupCountry.value` obtemos uma lista de pessoas que pertencem a esse país.

No segundo agrupamento temos `personGroupState.key` que será uma instância de estado e `personGroupState.value` que será as pessoas daquele estado, sendo assim tem 2 níveis de agrupamento, primeiro por país, depois por estado.
O resultado do agrupamento acima seria algo parecido com o mostrado abaixo:

[[images/componentes-group-2.png]]
 
**SortFunction**

É possível definir uma função costumizável para a ordenação dos itens.
```java
public int sortByCustom(Object o1, Object o2) {
   //return -1, 0 , 1 if o1 is less than, equal to or greater than co2
}
```
Na página, é necessário via EL o método de ordenação no atributo `sortFunction`:

```xml
<x:group value="#{groupComponentMB.people}" var="personGroupCountry" 
          groupBy="city.state.country" rowIndexVar="indexCountry"   
          sortFunction="#{countryMB.sortByCustom}"
          itemSortField="name" >   
 (..) 
</x:group>   
```
## Initializer

Componente para inicializar os objetos Lazy do Hibernate/JPA na view. Este componente evita o famoso `LazyInitializationException` ao fazer referência a um objeto lazy na view.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
value | | Expression Language | Caso seja informado, inicializa a expressão informada.
entityManager | | javax.persistence.EntityManager | Indica o entity manager a ser utilizado. Ao fazer isso a configuração EntityManagerFactory não é necessária.
property | value | String | Indica o atributo do componente pai que será inicializado. Por padrão é inicializado o atributo `value`.

**Utilização**

```xml
<h:outputText value="#{bean.entity.lazyAtribute.description}" >  
    <x:initializer/>  
</h:outputText>  
```
Para recuperar o entity manager e inicializar o objeto o xpert-framework precisa que seja definido o `EntityManagerFactory` e que seja devidamente configurado, isso pode ser visto na sessão [Configurando o EntityManagerFactory](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml#configurando-o-entitymanagerfactory). Essa configuração pode ser ignorada uma vez que definido o EntityManager do componente como mostrado abaixo.

**Informando o Entity Manager no initializer**

Caso não possua a configuração mencionada, é possível ainda usar o componente informando o Entity Manager. Isso não exige configuração, exige apenas que o esse EntityManager seja informado:

```xml
<h:outputText value="#{bean.entity.lazyAtribute.description}" >  
  <x:initializer entityManager="#{bean.entityManager}"/>  
</h:outputText>
```  

**Inicializar qualquer propriedade do componente pai**

Por padrão o initializer busca inicializar o atributo `value` do componente pai, mas é possível indicar qual atributo do componente pai ele irá processar bastando indicar o atributo `property`. No exemplo abaixo o atributo `header` do panel será inicializado:
```xml
<p:panel header="#{bean.entity.lazyAtribute.description}" >  
  <x:initializer property="header"/>  
</p:panel>  
```

**Inicializar qualquer expressão**

É possível ainda inicializar qualquer objeto informando a expressão do objeto através do atributo “value”. Isso torna mais dinâmica sua utilização, pois independe do componente pai. A baixo a expressão `#{bean.entity.lazyAtribute.description}` está sendo informada para ser inicializada:

```xml
<x:initializer value="#{bean.entity.lazyAtribute.description}" />  
<h:outputText value="#{bean.entity.lazyAtribute.description}" />  
```
O exemplo acima é equivalente a:
```xml
<h:outputText value="#{bean.entity.lazyAtribute.description}" >  
  <x:initializer/>  
</h:outputText>  
```

**Inicializar múltiplas expressões**

Outra opção disponível é a inicialização de múltiplas expressões:
```xml
<h:outputText value="#{bean.entity.lazyAtribute} - #{bean.entity.lazyAtribute2 }" >  
  <x:initializer/>  
</h:outputText>  
```
 
## Input Number
Componente para inserir mascara para valores numéricos. Útil por exemplo para valores monetários.

**Atributos**

Possui basicamente os mesmos atribustos de um inputText, adicionando os seguinte componentes:

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
allowNegative | false | Boolean	| Indica se podem ser informados valores negativos (deve-se pressionar a tecla ‘–‘ )
limit | 15 | Integer | Quantidade limite de casas numéricas (decimais e interias)
centsSeparator	| Conforme o Locale | String | Separador de centésimos
thousandsSeparator | Conforme o Locale	| String | Separador de milhares
centsLimit | 2 | Integer | Quantidades limite de números não inteiros

**Utilização**

Utilização Básica:
```xml
<x:inputNumber value="#{bean.value}" />  
```
Aceitando números negativos:
```xml
<x:inputNumber value="#{bean.value}" allowNegative="true"/>
```
 
## Legends
Composite Componente para exibir uma lista de commandos possíveis. Útil por exemplo para colocar um legenda no data table, especificando os botões “detalhar”, “editar” e “exclusão”.

**Atributos**

Possui os seguintes atributos:

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
vertical | false | Boolean | Indica se os itens devem ser dispostos na vertical, por padrão são 2 colunas.
edit | false | Boolean | Exibir item "Editar"
detail | false | Boolean | Exibir item "Detalhar"
delete | false	| Boolean | Exibir item "Exclusão"
download | false | Boolean | Exibir item "Download"
report | false | Boolean | Exibir item "Relatório"
select | false | Boolean | Exibir item "Selecionar"
print | false | Boolean	| Exibir item "Imprimir"
replace	| false | Boolean | Exibir item "Substituir"

**Utilização**

Utilização básica:
```xml
<x:legends detail="true" edit="true" delete="true"/> 
```
Legendas na posição vertical:
```xml
<x:legends detail="true" edit="true" delete="true" vertical="true"/> 
```
Como cabeçalho de uma coluna do dataTable:
```xml
<p:column>
    <f:facet name="header">  
        <x:legends detail="true" edit="true" delete="true"/>  
    </f:facet>  
</p:column>
```
 
# Mask
O componente **mask**, serve para inserir máscara no componente p:calendar, esse componente só passou a usar máscara a partir da versão 5.x do primefaces. Basicamente ele pega o formato de data atribuído para o componente e apartir dele é gerado uma máscara.
Por exemplo o padrão dd/MM/yyyy gera a máscara 99/99/9999, o padrão HH:mm gera  a máscara 99:99.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
placeHolder | _ (underline) | String | Assim como no `p:inputMask` o placeHolder serve para colocar um caractere que indica a máscara ao se colocar foco no campo.

**Utilização**

Utilizando o pattern dd/MM/yyyy (dia - mês - ano):
```xml
<p:calendar value="#{pessoaMB.entity.date}"  showOn="button" pattern="dd/MM/yyyy" >
	<x:mask/>
</p:calendar>
```
Utilizando o pattern HH:mm (hora - minuto):
```xml
<p:calendar value="#{pessoaMB.entity.date}"  showOn="button" pattern="HH:mm" >
	<x:mask/>
</p:calendar>
```

## Modal Messages
Componente para exibição de mensagens do JSF dentro de um dialog. É um composite componente que utiliza os componentes dialog e messages do primefaces.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
autoUpdate | false | Boolean | Indica se o componente deve se atualizar na requisição ajax
escape | true | Boolean	| Define se o conteúdo da mensagem deve ser escapado

**Utilização**

Utilização básica:
```xml
<x:modalMessages/>  
```
Utilização com autoUpdate:
```xml
<x:modalMessages autoUpdate="true"  />  
```

## PdfPrinter
**PDFPrinter** é um componente que exporta o HTML da página para PDF, ele foi feito usando frameworks já consolidados como o **flying-saucer** e **itext**.
Abaixo segue a lista de dependências necessárias:

framework | link
----------|-----------|
Flying Saucer |	https://code.google.com/p/flying-saucer/ 
iText |	http://itextpdf.com/ 
Jsoup |	http://jsoup.org/ 
HTML Cleaner | http://htmlcleaner.sourceforge.net/ 
Apache Batik (exportar SVG) | http://xmlgraphics.apache.org/batik/ 


Para projetos maven depencências necessárias para o componente são mostradas na [seção de dependências](https://github.com/xpert-framework/xpert-framework/wiki/Depend%C3%AAncias).

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
target | | String | Id do componente a ser exportado para PDF
fileName | | String | Nome do arquivo PDF que será gerado para download
orientation | portrait | String | Orientação do PDF, deve-se indicar "portrait" para retrato ou "landscape" para paisagem

**Utilização**

Para utilizar o component deve-se indicar o “target”, que será o id do componente a ser exportado:
```xml
<p:commandButton title="Export PDF" immediate="true" ajax="false" value="Export PDF">  
	<x:pdfPrinter target="exportTargetId" fileName="File Name" />  
</p:commandButton>
```
O componente download pode ser adicionado para gerar uma melhor experiência:
```xml
<p:commandButton title="Export PDF" immediate="true" ajax="false" value="Export PDF">  
            <x:download />  	
            <x:pdfPrinter target="exportTargetId" fileName="File Name" />             
</p:commandButton>
```
 
Exemplo de exportação de um `h:panelGroup`:

```xml
<p:commandButton title="Export PDF" immediate="true" ajax="false"
				 value="Export PDF">
	<x:download/>
	<x:pdfPrinter target="panelExport" fileName="Lorem Ipsum" />
</p:commandButton>

<h:panelGroup id="panelExport" layout="block" style="border: 1px solid black; padding: 10px;">   
    <h1>Title</h1>  
    <h2>Subtitle</h2>  
    <p>  
        Lorem ipsum dolor sit amet, <span style="color: red;">consectetur adipiscing elit</span>.   
        Cras at accumsan mauris. Nulla a accumsan nisl. Nam dapibus a velit quis consequat.   
        Mauris a volutpat sem. Suspendisse semper enim in enim gravida, quis maximus ante lobortis.
    </p>  
</h:panelGroup>
```

**Exportação de gráficos**

O pdfPrinter é compatível na exportação de gráficos baseados em **SVG**, como é o caso do **google charts** (que também está presente no **primefaces-extensions**).

Gráficos do próprio primefaces não são compatíveis pois são baseados em canvas.
Customização de estilos
A lib **flying-saucer** é compatível com a especificação CSS, sendo assim para adicionar os estilos basta adicionar nos estilos CSS.
Lembrando que é possível ainda adicionar o um CSS inline, e indicar o `media=print`, para que o estilo seja adicionado apenas na impressão, ou `media=screen` para que seja apenas na tela como mostrado abaixo:

```html
<style media="screen" style="text/css">
	.no-screen{display: none;}
</style>
<style media="print" style="text/css">
         /* mudar cor do cabeçalho das tabelas (apenas na impressão) */
	.ui-state-default {background-color: #e6e6e6 !important;}
	.no-print{display: none;}
</style>

<span class="no-screen">Este conteúdo não será exibido na tela, apenas na impressão</span>
<span class="no-print">Este conteúdo não será impresso</span>
```

## RestorableFilter

O componente **restorableFilter **indica que os filtros do `dataTable `que utilizam o `LazyDataModelImpl` serão mantidos na sessão. Assim caso seja realizado a filtragem da tabela (que deve ser um LazyDataModelImpl) esses filtros serão adicionados a sessão Http, e ao entrar na tela com o dataTable, esse já estará filtrado conforme os filtros informados previamente.

Esse componente não guarda os dados que são apresentados na tabela, ele guarda apenas os filtros, assim quando o dataTable for chamado novamente, a consulta será novamente realizada.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
target | | String | Id do dataTable que terá os filtros salvos.

**Utilização**

O restorableFilter deve ser usado antes do dataTable, como mostrado abaixo:

```xml
<x:restorableFilter target="dataTablePessoa"/>
<p:dataTable paginator="true" rows="10"
	         var="pessoa" id="dataTablePessoa"
	         value="#{pessoaMB.dataModel}" lazy="true" >
	
</p:dataTable>
```
Lembrando que no exemplo acima  `#{pessoaMB.dataModel}` deve ser um `LazyDataModelImpl`.

## Spread Checkbox/Radio

Componente para quebrar em colunas os components `h:selectManyCheckBox` e `h:selectManyRadio`.
Esses componentes são limitados a dizer apenas se são na horizontal e na vertical, com o componente spread é possível determinar a quantidade de colunas deles. Este componente adiciona ainda um estilo CSS para o background do checkbox marcado mudar a cor.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
columns | | Integer | Quantidade de colunas
highlight | true | Boolean | Indica se o estilo deve ser aplicado ou não nos itens selecionados

**Utilização**

Utilização básica:
```xml
<h:selectManyCheckbox >  
   <x:spread columns="3"/>  
   <f:selectItems value="#{bean.items}" />  
</h:selectManyCheckbox>  
```

## Sum, Avg, Min e Max
As funções `sum`, `avg`, `min` e `max`, são funções genéricas que podem ser usadas com o `LazyDataModelImpl `ou com listas da interface `java.util.Collection`.
* O "sum" retorna o somatório
* O "avg" retorna a média
* O "min" retorna o menor valor
* O "max" retorna o maior valor

Estas fuções recebem 2 parâmetros:

1. A Lista
1. O nome do campo a ser somado

**Exemplo de Utilização**

Considerando a classe `Person.java`, que possui o atributo `salary`, caso se tenha uma lista de pessoa, para o somar todos os salários, pode-se usar:
```xml
<h:outputText value="#{x:sum(personMB.list, 'salary')}">
```
Por padrão o sum, quando aplicado em coleções, retornará um `java.math.BigDecimal`, sendo assim podemos utilizar o convertNumber para formatá-lo na tela, como mostrado abaixo:
```xml
<h:outputText value="#{x:sum(pessoaMB.list, 'salary')}">
    <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
</h:outputText>
```
Retornando a **média** dos salários:
```xml
<h:outputText value="#{x:avg(pessoaMB.list, 'salary')}">
    <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
</h:outputText>
```
Retornando o **maior** dos salários:
```xml
<h:outputText value="#{x:max(pessoaMB.list, 'salary')}">
    <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
</h:outputText>
```
Retornando o **menor** dos salários:
```xml
<h:outputText value="#{x:min(pessoaMB.list, 'salary')}">
    <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
</h:outputText>
```
É possível ainda forçar que o retorno seja `Integer` ou `Long`, mas para isso o campo indicado deve corresponder ao tipo de retorno:

Retornando **Integer**:
```xml
<h:outputText value="#{x:sumInteger(pessoaMB.list, 'algumCampoInteger')}">
```
Retornando **Long**:
```xml
<h:outputText value="#{x:sumLong(pessoaMB.list, 'algumCampoLong')}">
```

**Somatório em um LazyDataModelImpl**

Umas das maiores vantagens do xpert-framework é a implementação do LazyDataModel do primefaces, utilizando JPA. Esse modelo faz as consultas de maneira paginada no banco, com isso não temos a lista completa, para que possamos utilizar o sum. Por conta disso, ao realizar um sum de um LazyDataModel será gerada uma query para trazer aquele somatório diretamento do banco, o HQL gerado é algo parecido com:
```sql
SELECT SUM(salary) FROM Person.class WHERE (...)
```
O mesmo vale para as funções avg, min e max:
```sql
SELECT AVG(salary) FROM Person.class WHERE (...)
SELECT MIN(salary) FROM Person.class WHERE (...)
SELECT MAX(salary) FROM Person.class WHERE (...)
```
Essa consulta irá considerar os filtros atuais da tabela, ou seja, poderão ser colocados restrições na cláusula _where_.
Para utilizar o sum com o LazyDataModel, é semelhante ao usado em coleções:
```xml
<h:outputText value="#{x:sum(personMB.dataModel, 'salary')}">
    <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
</h:outputText>
```
Para pegar apenas o somatório da página atual, basta apontar para o “wrappedData” (método que retorna os valores da página atual) do dataModel:
```xml
<h:outputText value="#{x:sum(personMB.dataModel.wrappedData, 'salary')}">
    <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
</h:outputText>
```

No exemplo abaixo é exibido o somatório, tanto da página atual, quanto o somatório geral (o outputPanel autoUpdate=true é para que ao ser filtrada a tabela, esse somatório também seja atualizado):
```xml
<p:outputPanel autoUpdate="true">
   <p:panelGrid columns="2">
 
       <h:outputLabel value="Salário (Página Atual):"/>
       <h:outputText value="#{x:sum(personMB.dataModel.wrappedData, 'salary')}">
           <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
       </h:outputText>
 
       <h:outputLabel value="Salário Total:"/>
       <h:outputText value="#{x:sum(personMB.dataModel, 'salary')}">
           <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
       </h:outputText>
 
 </p:panelGrid>
</p:outputPanel>
```

**Exbição de somatório no footer do dataTable**

Para exibir o somatório no footer do dataTable, é necessário usar o “facet=footer”, como mostrado abaixo:

```xml
<p:column headerText="Salário" sortBy="#{person.salary}"
       style="text-align: right;">
   <h:outputText value="#{person.salary}">
      <f:convertNumber minFractionDigits="2" maxFractionDigits="2" />
   </h:outputText>
   <f:facet name="footer">
      <h:outputText value="#{x:sum(personMB.dataModel, 'salary')}" id="sumSalary">
          <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
     </h:outputText>
   </f:facet>
</p:column>
```

Observação Importante: O primefaces ao fazer os eventos próprios do datatable, como paginação, filtrar e ordenar, não atualiza o footer, isso é um comportamento do componente `p:dataTable` (que até a versão 5.1 ainda persiste), já discutido em fóruns e no próprio  primefaces, segue alguns dos links abaixo:

* https://code.google.com/p/primefaces/issues/detail?id=1558
* http://forum.primefaces.org/viewtopic.php?f=3&t=18347
* http://stackoverflow.com/questions/24452834/how-to-ajax-update-an-item-in-the-footer-of-a-primefaces-datatable
* https://code.google.com/p/primefaces/issues/detail?id=4756

Para resolver isso, uma das soluções é usar um `p:remmoteCommand`, e inserir um `p:ajax` para cada evento, que será disparado ao completar os eventos da tabela (gerando assim uma nova requisição). Essa solução é mostrada abaixo:

```xml
<h:form id="formListPerson">
 
    <p:remoteCommand process="@this" update=":formListPerson:dataTablePerson:sumSalario"           
                                      name="updateSomatorio"/>
 
    <p:dataTable id="dataTablePerson" (... outros atributos omitidos) >
       <p:ajax event="sort" oncomplete="updateSomatorio()" />
       <p:ajax event="page" oncomplete="updateSomatorio()" />
       <p:ajax event="filter" oncomplete="updateSomatorio()" />
       <p:column headerText="Salário" sortBy="#{person.salary}" style="text-align: right;">
          <h:outputText value="#{person.salary}">
             <f:convertNumber minFractionDigits="2" maxFractionDigits="2" />
          </h:outputText>
          <f:facet name="footer">
             <h:outputText value="#{x:sum(personMB.dataModel, 'salary')}" id="sumSalario">
                  <f:convertNumber minFractionDigits="2" maxFractionDigits="2"/>
             </h:outputText>
          </f:facet>
      </p:column>
   </p:dataTable>
</h:form>
```




 



 