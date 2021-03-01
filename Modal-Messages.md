Componente para exibição de mensagens do JSF dentro de um dialog. É um composite componente que utiliza os componentes dialog e messages do primefaces.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
autoUpdate | false | Boolean | Apenas para versões anteriores ao *primefaces 7.0*. Indica se o componente deve se atualizar na requisição ajax |
escape | true | Boolean	| Define se o conteúdo da mensagem deve ser escapado |

**Utilização**

Utilização básica:
```xml
<x:modalMessages/>  
```
Utilização com autoUpdate:

```xml
<x:modalMessages>
 <p:autoUpdate/>
</x:modalMessages>
```

Para versões anteriores ao primefaces 7.0:


```xml
<x:modalMessages autoUpdate="true"  />  
```