- [BooleanSelectItens](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#booleanselectitens)
- [Confirmation](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#confirmation)
- [CPF e CNPJ](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#cpf-e-cnpj)
- [DataTableActions](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#datatableactions)
- [DataTableExporter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#datatableexporter)
- [Download](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#download)
- [FilterOnEnter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#filter-on-enter)
- [Find All Bean](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#find-all-bean)
- [Group](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#group)
- [Initializer](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#initializer)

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
 
<h2 id="download">Download</h2>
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

[imagem group exemplo 1]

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

[imagem group exemplo 2]
 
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
 

 



 
