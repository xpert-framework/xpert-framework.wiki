- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#introdu%C3%A7%C3%A3o)
- [Integração com o framework bootstrap](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#integra%C3%A7%C3%A3o-com-o-framework-bootstrap)
 - [Inserindo o bootstrap no seu projeto](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#inserindo-o-bootstrap-no-seu-projeto)
 - [Classes CSS utilitárias do xpert-framework](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#classes-css-utilit%C3%A1rias-do-xpert-framework)
 - [Estrutura de geração dos formulários usando o bootstrap](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#estrutura-de-gera%C3%A7%C3%A3o-dos-formul%C3%A1rios-usando-o-bootstrap)
- [Utilização Básica via componente Swing](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#utiliza%C3%A7%C3%A3o-b%C3%A1sica-via-componente-swing)
 - [Estrutura da classe para geração via componente Swing](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#estrutura-da-classe-para-gera%C3%A7%C3%A3o-via-componente-swing)
 - [Passo a passo da geração de classes via componente Swing](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#passo-a-passo-da-gera%C3%A7%C3%A3o-de-classes-via-componente-swing)
- [Utilização Básica via componente JSF](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#utiliza%C3%A7%C3%A3o-b%C3%A1sica-via-componente-jsf)
- [Estrutura de um CRUD gerado](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#estrutura-de-um-crud-gerado)
 - [Artefatos criados para cada Entidade](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#artefatos-criados-para-cada-entidade)
 - [Artefatos únicos](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#artefatos-%C3%BAnicos)
 - [Padrão da view para listagem de Registros - list](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#padr%C3%A3o-da-view-para-listagem-de-registros---list)
 - [Padrão da view para detalhamento do registro - detail](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#padr%C3%A3o-da-view-para-detalhamento-do-registro---detail)
 - [Padrão da view para criação e edição do registro - create](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#padr%C3%A3o-da-view-para-cria%C3%A7%C3%A3o-e-edi%C3%A7%C3%A3o-do-registro---create)
- [Atributos mapeados e seus respectivos componentes na View](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#atributos-mapeados-e-seus-respectivos-componentes-na-view)
- [Removendo o campo id da URL ao editar o Objeto](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#removendo-o-campo-id-da-url-ao-editar-o-objeto)


## Introdução

A geração de código pode ser feita de 2 maneiras a primeira delas é via **Swing** (disponibilizado a partir da versão 1.3), onde o código é gerado diretamente no projeto do desenvolvedor e a segunda é via Componente JSF onde é disponibilizada uma interface para que o código seja gerado, por ser web as classes não são salvas diretamente na máquina do desenvolvedor, em vez disso é exibido o código na tela e disponibilizado o download do código-fonte compactado.

## Integração com o framework bootstrap

A partir da versão 1.8, o xpert-maker passou a ser integrado com o framework bootstrap, dando assim a possibilidade de gerar código com layouts responsivos.

A utilização do bootstrap é totalmente opcional, e o xpert-framework não obriga sua utilização, ele apenas facita na geração de CRUDs que irão utilizar o bootstrap para gerar o layout responsivo.

### Inserindo o bootstrap no seu projeto

O bootstrap pode ser baixado diretante no site http://getbootstrap.com/. Atualmente o xpert-framework gera código baseado no bootstrap 3. 

Ao baixar o arquivo adicione o CSS e o javascript no seu projeto. Os arquivos principais do bootstrap são:

* **bootstrap.css** ou **bootstrap.min.css** (versão minificada)
* **bootstrap.js** ou **bootstrap.min.js** (versão minificada)

Adicione os arquivos no seu projeto, como no exemplo abaixo:

```html
<link rel="stylesheet" media="screen" href="#{request.contextPath}/css/bootstrap.min.css"/>
<script src="#{request.contextPath}/js/bootstrap.min.js"></script>
```

### Classes CSS utilitárias do xpert-framework

Para facilitar o desenvolvimento algumas classes CSS foram criadas para melhor integração do xpert-framework com o bootstrap.

Nome da classe CSS | Descrição
-------------------|---------
uix-calendar | Para o component `p:calendar`, esse CSS adiciona algumas regras para melhor visualização do calendar responnsivo
uix-dialog-fluid | Para o componente `p:dialog`, esse CSS deixa o tamanho do dialog dinâmico (em percentual do tamanho da tela)
uix-content-detail | Para o detalhamento, quando o campo possuir valor em branco, essa classe exibe um "espaço em branco" para melhor ajuste do conteúdo.

### Estrutura de geração dos formulários usando o bootstrap

Ao gerar o CRUD com o bootstrap usa o xpert-framework usa conceito de dividir a tela em 12 colunas, utilizando as classes do próprio bootstrap.
Para montar o formulário de cadastro, são usadas as classes do bootstrap para formulários, como a **form-group** e **form-control**.

Considerando a classe abaixo, `Pessoa.java`, veja os exemplos de forms gerados:

```java
@Entity
public class PessoaExemplo implements Serializable {

    @Id
    private Long id;  
	
    @Size(max = 200)
    @NotBlank
    private String nome;
    
    @Size(max = 100)
    @Email
    private String email;
    
    private BigDecimal salary;

}
```

**Exemplo de form para cadastro gerado**

Note a presença da classe `form-group`, circundando o label e o input.

```xml
<div class="container-fluid">
      <div class="row">
 	 <div class="form-group col-lg-4 col-md-6 col-sm-6 col-xs-12">
		<h:outputLabel for="nome" value="* #{msg['pessoa.nome']}:" />
		<p:inputText id="nome" value="#{pessoaMB.entity.nome}" 
			             maxlength="200"  styleClass="form-control"  />
            	</div>
	 <div class="form-group col-lg-4 col-md-6 col-sm-6 col-xs-12">
		<h:outputLabel for="email" value="#{msg['pessoa.email']}:" />
		<p:inputText id="email" value="#{pessoaMB.entity.email}" 
			             maxlength="100"  styleClass="form-control"  />
	</div>
	 <div class="form-group col-lg-4 col-md-6 col-sm-6 col-xs-12">
		<h:outputLabel for="salary:input" value="#{msg['pessoa.salary']}:" />
		<x:inputNumber id="salary" value="#{pessoaMB.entity.salary}" 
			               styleClass="form-control"/>
	</div>
     </div>
</div>
```

**Exemplo de form para detalhamento gerado**

Nesse caso é usada a classe `control-label` para os labels e a classe utilitário do xpert-framework `uix-content-detail` para os valores.


```xml
<div class="container-fluid">
      <div class="row">
	<div class="col-lg-4 col-md-6 col-sm-6 col-xs-12">
		<h:outputLabel value="#{msg['pessoa.nome']}:" styleClass="control-label" /><br/>
		<h:outputText value="#{pessoaMB.entity.nome}" styleClass="uix-content-detail"/>
	</div>
	<div class="col-lg-4 col-md-6 col-sm-6 col-xs-12">
		<h:outputLabel value="#{msg['pessoa.email']}:" styleClass="control-label" /><br/>
		<h:outputText value="#{pessoaMB.entity.email}" styleClass="uix-content-detail"/>
	</div>
	<div class="col-lg-4 col-md-6 col-sm-6 col-xs-12">
		<h:outputLabel value="#{msg['pessoa.salary']}:" styleClass="control-label" /><br/>
		<h:outputText value="#{pessoaMB.entity.salary}" styleClass="uix-content-detail">
			<f:convertNumber minFractionDigits="2" maxFractionDigits="2" />
		</h:outputText>
	</div>
     </div>
 </div>
```

## Utilização Básica via componente Swing

A partir da versão 1.3 do xpert-framework foi criado uma aplicação swing para geração de código, a vantagem é que o código é gerado diretamente no projeto do desenvolvedor.

### Estrutura da classe para geração via componente Swing

Primeiramente deve ser criada uma classe geradora no projeto que possui as classes modelo. Essa classe deve ser filha de **MakerSwingFrame** (pacote `com.xpert.maker`) sendo que ela é uma classe abstrata onde alguns métodos devem ser sobrescritos.
 
```java
public class Maker extends MakerSwingFrame {
    
    @Override
    public String getDefaultPackage() {
        return "com.xpert.showcase.model";
    }
    
    @Override
    public String getDefaultTemplatePath() {
        return "/template/mainTemplate.xhtml";
    }
    
    @Override
    public String getDefaultResourceBundle() {
        return "msg";
    }
    
    @Override
    public String getDefaultBaseDAOImpl() {
        return "com.xpert.showcase.application.BaseDAOImpl";
    }
   
    @Override
    public String getManagedBeanSuffix() {
        return "MB";
    }

    @Override
    public String getBusinessObjectSuffix () {
        return "BO";
    }

   @Override
   public PrimeFacesVersion getPrimeFacesVersion() {
	return PrimeFacesVersion.VERSION_5;
    }
   
   @Override
   public BootstrapVersion getBootstrapVersion () {
	return BootstrapVersion. VERSION_3;
    }

    @Override
    public Class getClassManagedBean() {
        return ClassMB.class;
    }

    @Override
    public String getResourceBundle() {
        return "/src/main/resources/bundles/messages_pt_BR.properties";
    }

    public static void main(String args[]) {
        run(new Maker());
    }
}
```

### Passo a passo da geração de classes via componente Swing

Após a classe `Maker.java` mostrada acima ser executada o resultado é o seguinte:

[[images/maker-tutorial-1.png]]
 
O campo "Package name" é utilizado para listar as classe do pacote informado, por padrão ele vem preenchido com o valor informado no método `getDefaultPackage()`.

Para buscar as classes clique no botão **"Search Classes"**, o resultado será o seguinte:

[[images/maker-tutorial-2.png]]
 
Selecione as classes que você deseja gerar, para selecionar todos clique em **"Select All"** e para remover a seleção clique em **"Select None"**.

Vá para a próxima aba **"Project Configuration"**.

Nessa aba deve-se informar os caminhos das classes, páginas e algumas configurações, como mostrado abaixo:
 
[[images/maker-tutorial-3.png]]

Note que o painel **"Others"** dessa aba já vem preenchido com os métodos que foram sobrescritos na classe, como o caminho dos XHTML, a versão do PrimeFaces e outros.

Nessa aba você deve informar o caminho das suas classes, por exemplo informar onde vai ficar o Managed Bean, DAO, DAOImpl, BO e onde suas views serão geradas (campo **"Location"**).

Ainda nessa aba também informe o padrão de pacotes para suas classes (campo **"Package"**).

Abaixo como esta aba ficaria preenchida: 

[[images/maker-tutorial-4.png]]
 
Ainda nesta aba os seguintes parâmetros podem ser configurados:

Nome do campo | Valor Padrão | Descrição
--------------|--------------|----------
Primefaces | Definida ao extender o `MakerSwingFrame` | Define a versão do primefaces do projeto 
Bootstrap |  | Define a versão do bootstrap a ser utilizada 
Date pattern | dd/MM/yyyy | Padrão de data para ser utilizado no `p:calendar` (gerado para os tipos date). 
Time pattern | HH:mm|Padrão de data para ser utilizado no `p:calendar` (gerado para os tipos time). 
Mask Calendar | true | Indica se a o calendar vai utilizar máscara. Versões anteriores a 5.x do primefaces não inserem máscara no `p:calendar`
Use CDI beans | false | Indica se no lugar de `@ManagedBean`, deve-se utilizar o `@Named` do CDI. O `@ViewScope` padrão do CDI só existe a partir do JSF 2.2
Generate securityArea | true | Indica se o CRUD gerado possui o `x:securityArea` para colocar o controle de acesso.

O passo seguinte é gerar as classes, vá para a aba **"Create Classes"**.

Nessa aba você pode realizar a geração das classes, e acompanhar o log de geração, como mostrado abaixo:
 
[[images/maker-tutorial-5.png]]

Clique em **"Create Classes"** e as classes serão escritas no seu projeto. O log de geração pode ser acompanhado no campo "Log". As mensagens de internacionalização podem ser pegas no campo **"I18N Resource Bundle"** e o Managed Bean com as classes pode ser pego na em **"Class Bean"**.

Caso você utilize uma classe para geração de permissão, pode copiar o que foi gerado na parte de controle de acesso. Esse código é gerado baseado no projeto base do xpert-framework.

No projeto do arquétipo (caso esteja utilizando o arquétipo): 

**1.** O i18n deve ser copiado para o `bundles/messages_pt_BR.properties` (módulo main no projeto EAR):

[[images/maker-tutorial-6.png]]
 
**2.** Os métodos do Class Bean devem ser copaiados para a classe `ClassMB.java` (módulo main), é importante verificar se o método já existe na classe assim evita erro de compilação na classe:

[[images/maker-tutorial-7.png]]
 
**3.** A parte de controle de acesso deve ser copiada para a classe GeracaoPermissao.java (módulo EJB no projeto EAR):
 
[[images/maker-tutorial-8.png]]

## Utilização Básica via componente JSF

A geração de código é feita baseada em uma entidade já existente.

Para utilizar o componente xpert-maker é necessário criar um **EntityManagerFactory** e defini-lo no arquivo **xpert-config.xml** para que o framework encontre o entity manager da aplicação.

O componente de geração de código chama-se **maker** possui a seguinte estrutura:

Chamada do componente:

```xml
<x:maker managedBean="com.xpert.showcase.mb.crud"   
                businessObject="com.xpert.showcase.bo"   
                dao="com.xpert.showcase.dao"   
                daoImpl="com.xpert.showcase.dao.impl"   
                baseDAO="com.xpert.showcase.dao.BaseDAOImpl"   
                resourceBundle="msg"   
                template="/template/mainTemplate.xhtml"
                viewPath="/view"   
                author="Author"   />  
```
 


Os atributos do componente maker são:

Atributo | Descrição
---------|----------
managedBean | Nome padrão dos pacotes dos ManagedBeans gerados.
businessObject | Nome padrão dos pacotes dos BusinessObjects (BOs) gerados.
dao | Nome padrão dos pacotes dos DAOs (interface) gerados.
daoImpl | Nome padrão dos pacotes da implementação dos DAOs gerados.
baseDAO	| Nome completo da classe padrão a ser utilizada como implementação do BaseDAO do xpert-framework.
resourceBundle | Nome do Resource Bundle a ser usado para acessar o arquivo de internacionalização.
template | Caminho do template a ser utilizadaos nos XHTML gerados.
viewPath | Caminho padrão das páginas geradas
author | Autoria da geração de código
managedBeanSuffix | Sufixo a ser utilizado no Managed Bean. Padrão é "MB", exemplo: `PessoaMB`
businessObjectSuffix | Sufixo a ser utilizado no Business Object. Padrão é “BO”, exemplo: PessoaBO
useCDIBeans | Indica se no lugar de `@ManagedBean`, deve-se utilizar o `@Named` do CDI. O `@ViewScope` padrão do CDI só existe a partir do JSF 2.2
datePattern | Padrão de data para ser utilizado no “p:calendar” (gerado para os tipos date). 
timePattern | Padrão de data para ser utilizado no “p:calendar” (gerado para os tipos time). 
maskCalendar | Indica se a o calendar vai utilizar máscara. Versões anteriores a 5.x do primefaces não inserem máscara no `p:calendar`
timePattern | Indica se no lugar de @ManagedBean, deve-se utilizar o @Named do CDI. O @ViewScope padrão do CDI só existe a partir do JSF 2.2
generatesSecurityArea | Indica se o CRUD gerado possui o `x:securityArea` para colocar o controle de acesso.

Após inserido na tela o maker é renderizado da seguinte maneira:
A primeira aba (**Configuration**) é usada para configurações do projeto:
 
[[images/maker-tutorial-9.png]]
 
Com a configuração do projeto realizada, basta ir para a segunda aba (Create Classes): 

[[images/maker-tutorial-10.png]]

Clicando em **Make Selected** ou em **Make All** será exibido o resultado da geração de código, os artefatos podem ser baixados através do botão **Download**:
 
[[images/maker-tutorial-11.png]]
 
## Estrutura de um CRUD gerado

### Artefatos criados para cada Entidade
 
**Classes Java**

[[images/maker-tutorial-12.png]]

Classe | Descrição
--------|----------
Managed Bean | Managed Bean do JSF seguindo a especificação, as classes geradas recebem a anotação `@ManagedBean` (`@Named` para o CDI) e o escopo `@ViewScoped`. O padrão da classe pode ser visto na sessão [Estrutura de um ManagedBean](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#managedbean-controller---abstractmanagedbean).
Business Object | Classe de regra de negócio. Esta classe é um session bean da especificação do EJB, recebe a anotação `@Stateless`. O padrão da classe pode ser vista em [Estrutura de um Business Object](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#classe-de-neg%C3%B3cio---abstractbusinessobject).
DAO | Interface que segue o padrão  Data Access Object.
DAO Impl | Implementação do DAO.

**XHTML**

[[images/maker-tutorial-13.png]]
 
XHTML |	Descrição
------|-----------
list | Página de listagem da entidade, nela é possível: detalhar, excluir, auditar exclusões e detalhar. Esta página recebe o include da view **detail** e do **menu**.
detail | Detalhamento da entidade, nele é possível ainda auditar da entidade.
create | Página de criação da entidade. Esta página recebe include do **formCreate** e do **menu**.
formCreate | Form para criação da entidade. Esta página é separada do create pois assim fica mais dinâmica e pode ser utilizada em forma da includes em outras páginas.
menu | Possui os links de acesso às páginas de **create** e **list**

### Artefatos únicos

Esses são artefatos onde geralmente só se existe um por projeto. Eles só são gerados a partir do componente JSF não sendo possível a geração através do componente Swing.

[[images/maker-tutorial-14.png]]

Artefato | Descrição
---------|----------
messages | Arquivo de internacionalização.
mainTemplate.xhtml | Template genérico para o projeto.
menu.xhtml | Possui os links de acessos aos CRUDs gerados.

### Padrão da view para listagem de Registros - list

A view de listagem consiste em um **dataTable** (`LazyDataModel` paginado no banco), sendo que para cada registro se tem a opção de **detalhar**, **editar** e **excluir**. Essa tabela ainda a opção de listar as exclusões (que foram capturadas a partir do **xpert-audit**).

As colunas são geradas dinamicamente a partir dos atributos da entidade, ou seja, para cada atributo existe uma coluna (com exceção os tipos de listas (`List`, `Collection`, etc...)).

[[images/maker-tutorial-15.png]]

### Padrão da view para detalhamento do registro - detail

A view de detalhamento é usada na forma de include (sendo exibida dentro de um dialog) para a listagem. Basicamente ele lista os atributos da classe em forma de texto. O detalhamento ainda gera o componente “Auditing” para detalhe da auditoria da entidade.
 
[[images/maker-tutorial-16.png]]

### Padrão da view para criação e edição do registro - create

O XHTML gerado para a criação de views consiste basicamente em includes do menu e do **formCreate**. Os campos em si estão concentrados no xhtml `formCreate{entidade}.xhtml`. Essa separação possibilita futuras reutilizações na forma de include para o form.
 
[[images/maker-tutorial-17.png]]

## Atributos mapeados e seus respectivos componentes na View

Cada tipo de atributo possui um componente correspondente gerado na tela através do maker, por exemplo uma String corresponde a um inputText (`p:inputText`). Abaixo segue a lista completa por tipo de atributo.

**Atributos java**

Tipo de Atributo | Componente Renderizado | Tipo de Componente
-----------------|------------------------|------------------
String | p:inputText | Primefaces
boolean	| h:selectBooleanCheckbox | JSF
BigDecimal e Double | x:inputNumber | Xpert-framework
Integer e Long	| p:inputMask (mask = 9?999999999) | Primefaces
Date e Calendar	| p:calendar | Primefaces

**Atributos de relacionamentos JPA**

Tipo de Atributo | Componente Renderizado | Tipo de Componente
-----------------|------------------------|------------------
@ManyToOne | h:selectOneMenu | JSF
@ManyToMany | h:selectManyCheckbox | JSF

Observações:

* Para relacionamentos que estejam `LAZY`, o xpert-maker insere o componente `x:initializer`.
* Para pegar o objeto por completo os componentes `h:selectOneMenu` e `h:selectManyCheckbox` exigem um conversor, para esses casos o xpert-maker insere o conversor genérico **entityConverter**.
* Para campos campos boolean na exibição na listagem e no detalhamento é inserido o conversor **yesNoConverter** para exibição de Sim (true) e Não (false) na view.

## Removendo o campo id da URL ao editar o Objeto

Por padrão o CRUD gerado pelo xpert-framework, insere o id na URL para carregar o objeto, esse id é enviado da tela de listagem para a tela de cadastro. Em determinados casos, é necessário esconder esse campo, ou ainda não permitir que seja digitado o id na URL.

O botão padrão para edição é o `p:button`, que gera uma requisição GET, ele é gerado como mostrado abaixo:

```xml
<p:button icon="ui-icon-pencil" outcome="createPessoaExemplo" title="#{xmsg['edit']}">
	<f:param name="id" value="#{pessoaExemplo.id}" />
</p:button>
```

Para mudar que o id não seja passado na URL é necessário definir os atributos “entity” e “outcome”, que indicam a entidade e a página de destino respectivamente, e para que seja gerado uma requisição POST deve-se usar um `p:commandButton` (`ajax=false`), como mostrado abaixo:

```xml
<p:commandButton icon="ui-icon-pencil"  action="#{pessoaExemploMB.putEntityInRequest}"
		       ajax="false" title="#{xmsg['edit']}" >
   <f:setPropertyActionListener value="#{pessoaExemplo}" target="#{pessoaExemploMB.entity}" />
   <f:setPropertyActionListener value="createPessoaExemplo" target="#{pessoaExemploMB.outcome}" />
</p:commandButton>
```

Para evitar que seja possível ainda assim digitar o id na URL e carregar o objeto deve-se sobrescrever o seguinte método no Managed Bean:

```java
@Override
public boolean isLoadEntityOnPostConstruct() {
	return false;
}
```
 