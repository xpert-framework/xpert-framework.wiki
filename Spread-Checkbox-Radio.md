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