  - [Guia de migração oficial do primefaces](#guia-de-migra%C3%A7%C3%A3o-oficial-do-primefaces)
  - [Alteração na utilização do widgetVar](#altera%C3%A7%C3%A3o-na-utiliza%C3%A7%C3%A3o-do-widgetvar)
  - [Alteração da utilização do atributo autoUpdate](#altera%C3%A7%C3%A3o-da-utiliza%C3%A7%C3%A3o-do-atributo-autoupdate)
  - [Substituição da classe RequestContext](#substitui%C3%A7%C3%A3o-da-classe-requestcontext)
  - [O atributo appendToBody não existe mais e deve-se usar appendTo](#o-atributoappendtobody-n%C3%A3o-existe-mais-e-deve-se-usar-appendto)
  - [Atributo unique é obrigatório no  componente p:collector](#atributo-unique-%C3%A9-obrigat%C3%B3rio-no-componente-pcollector)
  - [Ao utilizar o p:summaryRow é obrigatório indicar o sortBy](#ao-utilizar-opsummaryrow-%C3%A9-obrigat%C3%B3rio-indicar-osortby)
  - [Atributo global no autoComplete não existe mais](#atributo-global-no-autocomplete-n%C3%A3o-existe-mais)
  - [Alteração no menuModel DefaultMenuItem](#altera%C3%A7%C3%A3o-no-menumodel-defaultmenuitem)
  - [Versão da dependência POI](#vers%C3%A3o-da-depend%C3%AAncia-poi)
  - [Primefaces-Extensions](#primefaces-extensions)


### Guia de migração oficial do primefaces

Para o roteiro completo de migração do primefaces, eles disponibilizam a página abaixo para isso:

https://github.com/primefaces/primefaces/wiki/Migration-Guide

Abaixo é um resumo de ajustes necessários para xpert-framework e o primefaces.

### Alteração na utilização do widgetVar

O uso do widgetVar mudou, agora é necessário usar `PF('widgetName')` (isso mudou após o **primafaces-3.4.0**)

Para facilitar, é possível substituir via expressão regular nas páginas XHTML (talvez seja necessário também nos ManagedBeans)

Substituir de `\=\"(\w*)\.(show\(\)|hide\(\)|clear\(\))` para `="PF('$1').$2`

### Alteração da utilização do atributo autoUpdate

O `x:modalMessages` não deve mais usar `autoUpdate="true"` e sim o componente do primefaces `p:autoUpdate` (isso mudou no **primeface-7.0.0**).

Substituir:

```xml
<x:modalMessages autoUpdate="true"/>
```
Para:

```xml
<x:modalMessages>      
   <p:autoUpdate/>
</x:modalMessages>
```

Essa alteração também afeta componentes do primefaces que utilizam o autoUpdate, como o `p:outputPanel`, `p:messages` e `p:growl`:

Era:

```xml
<p:outputPanel autoUpdate="true" >
....
</p:outputPanel>
```

Agora é:

```xml
<p:outputPanel>
    <p:autoUpdate/>
</p:outputPanel>
```

### Substituição da classe RequestContext 

A partir do **primefaces-7.0.0** a classe `org.primefaces.context.RequestContext` não existe mais, agora a API do primefaces deve ser acessada pelo `PrimeFaces.current()`, como mostrado abaixo:


`RequestContext.getCurrentInstance()` mudou para `PrimeFaces.current()`.

Como era antes:

```java
RequestContext.getCurrentInstance().execute("PF('dialog').show()");
```

Agora é assim: 

```java
PrimeFaces.current().executeScript("PF('dialog').show()");
```

### O atributo appendToBody não existe mais e deve-se usar appendTo

Nos componentes que utilizavam o atributo `appendToBody` como o `p:dialog`, `p:overlayPanel` agora deve-se utilizar `appendTo="@(body)"`.

Antes:

```xml
<p:dialog appendToBody="true" 
```

Agora:

```xml
<p:dialog appendTo="@(body)" >
```

### Atributo unique é obrigatório no  componente p:collector

Agora deve-se indicar o unique;

```xml
<p:collector unique="true" value="#{objeto}" removeFrom="#{mb.lista}"/>
```

### Ao utilizar o p:summaryRow é obrigatório indicar o sortBy
 
A partir do `primefaces-4.0.0` no `p:dataTable` indicar o  `sortBy="#{objeto.campoOrdenacao}"` ao usar o `p:summaryRow`

### Atributo global no autoComplete não existe mais

No coomponente `p:autoComplete` o atributo global deixou de existir e ele deve ser indicado através do `p:ajax`

Substituir:

```xml
<p:autoComplete global="false" >
    ...
<p:autoComplete>
```

Para:

```xml
<p:autoComplete>
   <p:ajax event="query" global="false"/>
   ...
<p:autoComplete>
```

### Alteração no menuModel DefaultMenuItem 

A partir do **primefaces-7.0.0** para definir a URL a ser navegada não utilizar `setUrl`, e sim o `setOutcome`

```java
DefaultMenuItem item = new DefaultMenuItem();
item.setOutcome(permissao.getUrlMenuVerificado());
```

Para usar no XHTML  no `p:menuitem` também deve-se mudar o atributo de `url` para `outcome`: 

```xml
<p:menuitem value="Pessoa" outcome="/views/pessoa/createPessoa.jsf" />
```

### Versão da dependência POI

A partir do **primefaces-7.0.0** é necessário atualizar as dependências da lib **poi**:

```xml
<dependency>
   <groupId>org.apache.poi</groupId>
   <artifactId>poi-ooxml</artifactId>
   <version>4.1.2</version>
</dependency>
<dependency> 
   <groupId>org.apache.poi</groupId> 
   <artifactId>poi</artifactId> 
   <version>4.1.2</version> 
</dependency>
```

### Primefaces-Extensions

Utilizar a release-notes abaixo para pegar versão compatível do **primefaces-extensions** e o respectivo **primefaces**

https://github.com/primefaces-extensions/primefaces-extensions.github.com/wiki/Release-Notes




