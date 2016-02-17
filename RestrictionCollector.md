## Introdução

**RestritionCollector** é um componente para adicionar restrições em Listas e em `LazyDataModel`. Esse componente facilita a customização de filtros e permite se fácil a implementação de filtros que sejam fora coluna da tabela do primefaces.

Existem 2 componentes para isso  o `x:restriction` e `x:restrictionCollector`

## Componente x:restriction

Esse componente indica quais serão os filtros de entrada que serão enviados para o LazyDataModel ou para a lista em questão.

**Atributos**

**Exemplo de uso**

Usando com um `p:inputText`

```xml
<p:inputText>  
    <x:restriction property="name" />  
</p:inputText> 
```

Definindo o tipo de restrição (por padrão a restrição é "eq")

```xml
<p:inputText>  
    <x:restriction property="name" type="like" />  
</p:inputText> 
```

Utilizando em um **combobox**:

```xml
<h:outputLabel value="Group:"/>  
   <h:selectOneMenu converter="entityConverter"   >  
   <x:restriction property="group" />  
   <f:selectItem itemLabel="#{xmsg['select']}" />  
   <f:selectItems value="#{findAllBean.get(classMB.group)}" var="group"  itemLabel="#{group}"/>  
</h:selectOneMenu>   
```

## Componente x:restrictionCollector