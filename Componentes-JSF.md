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
- [PDFPrinter](https://github.com/xpert-framework/xpert-framework/wiki/PdfPrinter)
- [RestorableFilter](https://github.com/xpert-framework/xpert-framework/wiki/RestorableFilter)
- [Spread Checkbox/Radio](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#spread-checkboxradio)
- [Sum, Avg, Min e Max](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#sum-avg-min-e-max)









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




 



 