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