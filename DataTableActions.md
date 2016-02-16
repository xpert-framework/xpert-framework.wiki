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