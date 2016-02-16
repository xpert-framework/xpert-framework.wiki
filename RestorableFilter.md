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
