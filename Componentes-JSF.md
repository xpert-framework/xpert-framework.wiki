- [BooleanSelectItens](https://github.com/xpert-framework/xpert-framework/wiki/BooleanSelectItens)
- [Confirmation](https://github.com/xpert-framework/xpert-framework/wiki/Confirmation)
- [CPF e CNPJ](https://github.com/xpert-framework/xpert-framework/wiki/CPF-e-CNPJ)
- [DataTableActions](https://github.com/xpert-framework/xpert-framework/wiki/DataTableActions)
- [DataTableExporter](https://github.com/xpert-framework/xpert-framework/wiki/DataTableExporter)
- [DateFilter](https://github.com/xpert-framework/xpert-framework/wiki/DateFilter)
- [Download](https://github.com/xpert-framework/xpert-framework/wiki/Componente-Download)
- [FilterOnEnter](https://github.com/xpert-framework/xpert-framework/wiki/Filter-On-Enter)
- [Find All Bean](https://github.com/xpert-framework/xpert-framework/wiki/Find-All-Bean)
- [Group](https://github.com/xpert-framework/xpert-framework/wiki/Group)
- [Initializer](https://github.com/xpert-framework/xpert-framework/wiki/Initializer)
- [InputNumber](https://github.com/xpert-framework/xpert-framework/wiki/Input-Number)
- [Legends](https://github.com/xpert-framework/xpert-framework/wiki/Legends)
- [Mask](https://github.com/xpert-framework/xpert-framework/wiki/Mask)
- [Modal Messages](https://github.com/xpert-framework/xpert-framework/wiki/Modal-Messages)
- [PDFPrinter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#pdfprinter)
- [RestorableFilter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#restorablefilter)
- [Spread Checkbox/Radio](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#spread-checkboxradio)
- [Sum, Avg, Min e Max](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#sum-avg-min-e-max)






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




 



 