## Confirmation

Componente para exibir uma confirmação da ação feita a partir de um `commandButton` ou `commandLink`. Sua idéia é semelhante a de um “confirm” do javascript, porém integrado com os componentes command ajax e não ajax.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
**message**| Confirma? | String | Define a mensagem a ser exibida de confirmação (o valor padrão é internacionalizado)
**confirmLabel**| Sim | String | Define a valor do botão de confirmação.
**cancelLabel**| Não | String | Define o valor do botão da não confirmação

Utilização
Usando commandButton do JSF com ajax:
```xml
<h:commandButton value="Submit" >  
   <f:ajax render="@form" execute="@form"/>  
   <x:confirmation/>  
</h:commandButton>  
```
Usando commandButton do Primefaces e definindo uma mensagem customizada:
```xml
<p:commandButton process="@form" update="@form" value="Submit (With custom message)" >  
    <x:confirmation message="Are you sure?" confirmLabel="Of course" cancelLabel="No way"/>  
</p:commandButton>  
```
Ao se utilizar o `commandLink` do primefaces, devido ao seu comportamento não é possível utilizar o confirmation. Pelos testes realizados, quando se adiciona algum componente a ele, além do confirmation, então o confirmation é renderizado.
