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