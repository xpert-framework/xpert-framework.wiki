## BooleanSelectItens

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