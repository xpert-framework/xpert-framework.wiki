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