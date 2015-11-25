- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#introdu%C3%A7%C3%A3o)
- [Criação do projeto](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#cria%C3%A7%C3%A3o-do-projeto)
- [Classes modelo de Empresa e Usuario](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#classes-modelo-de-empresa-e-usuario)
  - [Empresa.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#empresajava)
  - [Usuario.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#usuariojava)
- [Alterando o CRUD de usuários](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#alterando-o-crud-de-usu%C3%A1rios)
  - [formCreateUsuario.xhtml](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#formcreateusuarioxhtml)
  - [listUsuario.xhtml](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#listusuarioxhtml)
  - [UsuarioBO.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#usuariobojava)
  - [UsuarioMB.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#usuariombjava)
- [Alterando o SessaoUsuarioMB e SessaoUtils](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#alterando-o-sessaousuariomb-e-sessaoutils)
  - [SessaoUsuarioMB.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#sessaousuariombjava)
  - [SessaoUtils.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#sessaoutilsjava)
- [Alterando as páginas XHTML](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#alterando-as-p%C3%A1ginas-xhtml)
  - [home.xhtml](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#homexhtml)
  - [mainTemplate.xhtml](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#maintemplatexhtml)
  - [FindAllBean.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#findallbeanjava)
- [Criando os CRUDs que utilizarão a empresa](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#criando-os-cruds-que-utilizar%C3%A3o-a-empresa)
  - [Classes Modelo](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#classes-modelo)
  - [Passo a passo da geração dos CRUDs](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#passo-a-passo-da-gera%C3%A7%C3%A3o-dos-cruds)
  - [Geração do CRUD de TipoProduto.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#gera%C3%A7%C3%A3o-do-crud-de-tipoprodutojava)
  - [Geração do CRUD de Produto.java](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#gera%C3%A7%C3%A3o-do-crud-de-produtojava)
  - [Executando o projeto](https://github.com/xpert-framework/xpert-framework/wiki/Projeto-com-estrutura-multi-empresa-indicando-a-empresa-nos-objetos#executando-o-projeto)


## Introdução

Aqui será mostrado um exemplo a partir de um projeto do archetype onde a idéia é que o sistema seja acessado por várias empresas e cada empresa veja apenas os seus dados.

Sobre o assunto segue algumas leituras recomendadas:

* [Transforme aplicações web em serviços Multi Tenant (Devmedia)](http://www.devmedia.com.br/transforme-aplicacoes-web-em-servicos-multi-tenant/28881)
* [Um produto para muitos clientes: implementando multitenancy (Caelum)](http://blog.caelum.com.br/um-produto-para-muitos-clientes-implementando-multitenancy/)

Existem diferentes formas para que isso seja feito, mas nesse exemplo as entidades possuirão um relacionamento com a empresa (através de uma coluna `empresa_id`) e cada usuário será de uma empresa, assim um usuário não consegue visualizar dados de outra empresa.

O projeto possuirá as seguintes características:

* Apenas um banco de dados será utilizado, a diferenciação da empresa é por uma coluna nas tabelas que indica o identificador da empresa
* Cada usuário será vinculado a **UMA** empresa, sendo que a empresa pode ter **N** usuários
* Existe a possibilidade de se criar um **super usuário**, e ele tem acesso a visualizar todos os dados. Este usuário deve ser considerado como o administrador do sistema

## Criação do projeto

Para criar o projeto basta seguir a documentação como descrito na seção [Criando um projeto a partir do arquétipo maven](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#criando-um-projeto-a-partir-do-arqu%C3%A9tipo-maven) nesse exemplo o nome do projeto será `loja` e o nome dos pacotes `br.com.xpertsistemas.loja`.

O projeto usado nesse exemplo está disponível para download [aqui](tutoriais/files/loja.rar)

## Classes modelo de Empresa e Usuario

A classe base do projeto será a classe `Empresa.java`, esta classe define quem será o cliente atual do sistema. Nesse exemplo ela está bem simples, apenas com os campos `id`, `ativo`, `nome`, `cnpj`, `endereco` (para simplificar endereço vai ser String mesmo) mas dependendo de cada necessidade ela pode ser incrementada.

### Empresa.java

A classe `Empresa.java` será criada no pacote `br.com.xpertsistemas.loja.modelo.controleacesso`:

```java
package br.com.xpertsistemas.loja.modelo.controleacesso;

import java.io.Serializable;
import javax.persistence.*;
import javax.validation.constraints.Size;
import org.hibernate.validator.constraints.NotBlank;

@Entity
public class Empresa implements Serializable {

    @Id
    @SequenceGenerator(name = "Empresa", allocationSize = 1, sequenceName = "empresa_id_seq")
    @GeneratedValue(generator = "Empresa")
    private Long id;

    @Size(max = 200)
    @NotBlank
    private String nome;

    @Size(max = 14)
    @NotBlank
    private String cnpj;

    @Size(max = 200)
    @NotBlank
    private String endereco;

    @OneToMany(mappedBy = "empresa")
    private List<Usuario> usuarios;

    private boolean ativo = true;

    public Empresa() {
    }

    //Atenção! gerar os getters e setters pela IDE
    //sobrescrever o equals e hashcode, marcando apenas o campo "id"

    @Override
    public String toString() {
        return nome;
    }

}
```

Lembre-se de gerar os `getters` e `setters` e sobre sobrescrever o `equals` e `hashcode`, marcando apenas o campo `id`.

Após criar classe `Empresa.java`, deve-se gerar o CRUD a partir do **maker**, para isso utilize o tutorial [Passo a passo da geração de classes](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#passo-a-passo-da-gera%C3%A7%C3%A3o-de-classes-via-componente-swing).

### Usuario.java

Alterando a classe `Usuario.java` e criar o campo `empresa`:

```java
@ManyToOne
private Empresa empresa;
```

Nesse caso não será necessário colocar o `@NotNull` em `empresa`, pois o super usuário não possui empresa. Não esqueça os `getters` e `setters`.

## Alterando o CRUD de usuários

No cadastro de usuários existirá a seguinte regra, caso o usuário logado no sistema seja super usuário então pode-se selecionar a empresa, senão a empresa será a empresa atual da sessão.

Adicionar no `messages.properties`:

```properties
usuario.empresa=Empresa
required.empresa=Empresa é Obrigatório
```

Na classe `ClassMB.java` adicionar o seguinte método:

```java
public Class getEmpresa() {
    return Empresa.class;
}
```

### formCreateUsuario.xhtml

Alterar `formCreateUsuario.xhtml` (dentro de `{páginas web}/view/controleAcesso/usuario`) e adicionar o combobox de empresa:

```xml
<div class="row">
	<h:panelGroup layout="block"  styleClass="form-group col-lg-6 col-md-12 col-sm-12 col-xs-12"  rendered="#{sessaoUsuarioMB.user.superUsuario}">
		<h:outputLabel value="#{msg['usuario.empresa']}:" />
		<h:selectOneMenu value="#{usuarioMB.entity.empresa}" converter="entityConverter" styleClass="form-control" >
			<f:selectItem itemLabel="#{xmsg.select}"/>
			<f:selectItems value="#{findAllBean.get(classMB.empresa)}"
						   var="empresa" itemLabel="#{empresa.nome}"/>
		</h:selectOneMenu>
	</h:panelGroup>
</div>
```

Esse trecho acima pode ser adicionado logo antes da `<div class="row">` que possui o campo `nome`. Perceba que o `rendered="#{sessaoUsuarioMB.user.superUsuario}"` faz com que esse combo apareça apenas para o super usuário.

### listUsuario.xhtml

Alterar o `listUsuario.xhtml` para incluir a coluna da empresa:

```xml
<p:column headerText="#{msg['usuario.empresa']}" sortBy="#{usuario.empresa.nome}"
		  filterBy="#{usuario.empresa.id}" rendered="#{sessaoUsuarioMB.user.superUsuario}"
		  filterOptions="#{findAllBean.getSelect(classMB.empresa)}" >
	<f:facet name="header">
		<h:outputText value="#{msg['usuario.empresa']}"/>
	</f:facet>
	<h:outputText value="#{usuario.empresa.nome}" />
</p:column>
```

### UsuarioBO.java

Alterar a classe `UsuarioBO.java`, logo no início do método `save(Usuario usuario)`:

após o `boolean novo = usuario.getId() == null;` inserir:

```java
//caso seja um novo registro e nao seja super usuario, setar a empresa da sessao
//no caso de super usuario a empresa sera selecionada na tela
Usuario usuarioLogado = SessaoUtils.getUser();
if(novo && usuarioLogado.isSuperUsuario() == false){
	usuario.setEmpresa(usuarioLogado.getEmpresa());
}
```

### UsuarioMB.java

Na classe `UsuarioMB.java`, devemos colocar algumas verificações:

**1** - Verificar se o objeto atual a ser editado é da mesma empresa do usuário atual, para isso altere o método `init()`:

```java
@Override
public void init() {
	//se nao for super usuario verificar se o objeto atual eh o da empresa atual
	if (!SessaoUtils.isSuperUsuario()) {
		//caso a empresa da sessao seja diferente do objeto atual, limpar o objeto
		if (getEntity() != null  && !SessaoUtils.getEmpresa().equals(getEntity().getEmpresa())) {
			setEntity(new Usuario());
		}
	}
}
```

**2** - Adicionar as restrições para que o na listagem apareça apenas os usuários da empresa do usuário (o super usuário pode ver tudo). Para isso sobrescreva o método `getDataModelRestrictions()`:

```java
@Override
public List<Restriction> getDataModelRestrictions() {
	if (!SessaoUtils.isSuperUsuario()) {
		Restrictions restrictions = new Restrictions();
		restrictions.add("empresa", SessaoUtils.getEmpresa());
		return restrictions;
	}
	return null;
}
```

## Alterando o SessaoUsuarioMB e SessaoUtils

### SessaoUsuarioMB.java

Na classe `SessaoUsuarioMB.java` criar os atributos:

```java
@EJB
private EmpresaDAO empresaDAO;
//empresa atual da sessao
private Empresa empresa;
private List<Empresa> empresas;
```

Criar os `getters `e `setters` dos atributos `empresa` e `empresas`.

Ao final do método `createSession()`, adicionar o seguinte trecho de código:

```java
//se nao for super usuario setar a empresa atual a empresa do proprio usuario
if (user.isSuperUsuario() == false) {
	empresa = user.getEmpresa();
	empresas = new ArrayList<Empresa>();
	empresas.add(empresa);
} else {
	//para super usuario carregar todas as empresas
	empresas = empresaDAO.listAll("nome");
	//setar a empresa como sendo a primeira ocorrencia da lista
	if (empresas != null && !empresas.isEmpty()) {
		empresa = empresas.get(0);
	}
}
```

### SessaoUtils.java

Na classe `SessaoUtils.java` (pacote `util`) adicionar o seguinte método:

```java
/**
 * Retorna a empresa da sessao
 * @return a Empresa atual da sessao setado em #{sessaoUsuarioMB.empresa}
 */
public static Empresa getEmpresa() {
	if (FacesContext.getCurrentInstance() != null) {
		return (Empresa) FacesUtils.getBeanByEl("#{sessaoUsuarioMB.empresa}");
	}
	return null;
}
```

Caso não exista o método `isSuperUsuario()` na classe `SessaoUtils.java`, este deve ser criado:

```java
/**
 *
 * @return se o usuario da sessao eh um super usuario
 */
public static boolean isSuperUsuario() {
	Usuario usuario = getUser();
	return usuario != null && usuario.isSuperUsuario();
}
```

## Alterando as páginas XHTML

### home.xhtml

Na página `home.xhtml` iremos colocar um combobox para a seleção de empresas (lembrando que apenas o super usuário pode selecionar a empresa).

Nesse caso, o super usuário só poderá trocar a empresa atual na página `home.xhtml`.

Para isso no arquivo `home.xhtml` (pasta `view`), logo abaixo de `<div class="container-fluid">`, adicionar:

```xml
<div class="row">
	<h:panelGroup layout="block"  styleClass="pull-right col-lg-4 col-md-6 col-sm-12 col-xs-12" rendered="#{sessaoUsuarioMB.user.superUsuario}">
		<h:form styleClass="form-horizontal">
			<div class="form-group">
				<h:outputLabel value="#{msg['usuario.empresa']}:" styleClass="col-sm-2 control-label"/>
				<div class="col-sm-10">
					<h:selectOneMenu value="#{sessaoUsuarioMB.empresa}" converter="entityConverter" styleClass="form-control"
									 required="true" requiredMessage="#{msg['required.empresa']}">
						<p:ajax process="@this" update="@all"/>
						<f:selectItems value="#{sessaoUsuarioMB.empresas}"
									   var="empresa" itemLabel="#{empresa.nome}"/>
					</h:selectOneMenu>
				</div>
			</div>
		</h:form>
	</h:panelGroup>
</div>
```

**Observação:** nesse exemplo, a lista `#{sessaoUsuarioMB.empresas}` possui escopo de sessão, ou seja, ao cadastrar uma nova empresa, para que essa lista seja atualizada, é necessário sair do sistema e entrar novamente.

### mainTemplate.xhtml

No arquivo `mainTemplate.xhtml` (pasta `template`), logo abaixo de  `<h:outputText value="#{sessaoUsuarioMB.user.nome}"/>` adicionar:

```xml
<h:outputText value="#{sessaoUsuarioMB.empresa.nome}" styleClass="bold"/><br/>
```

O trecho acima vai fazer com que seja listado o nome da empresa atual logo no template, assim o usuário vai saber a empresa atual.

### FindAllBean.java

A classe `FindAllBean.java` pacote `mb.padrao` tem como objetivo recuperar todos os objetos de uma determinada entidade, pelo fato de que agora teremos a figura da **empresa** em alguns casos, então é necessário alterar essa classe para que nessas entidades seja considerado a empresa da sessão.

Alguns métodos serão adicionados a classe e outros alterados, segue a nova classe:

```java
package br.com.xpertsistemas.loja.mb.padrao;

import br.com.xpertsistemas.loja.modelo.controleacesso.Perfil;
import br.com.xpertsistemas.loja.modelo.controleacesso.Permissao;
import br.com.xpertsistemas.loja.modelo.controleacesso.SituacaoUsuario;
import br.com.xpertsistemas.loja.modelo.controleacesso.TipoRecuperacaoSenha;
import br.com.xpertsistemas.loja.modelo.controleacesso.Usuario;
import br.com.xpertsistemas.loja.modelo.email.TipoAssuntoEmail;
import br.com.xpertsistemas.loja.modelo.produto.Produto;
import br.com.xpertsistemas.loja.modelo.produto.TipoProduto;
import br.com.xpertsistemas.loja.util.SessaoUtils;
import com.xpert.faces.bean.ClassModel;
import com.xpert.persistence.query.Restriction;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import javax.faces.bean.ManagedBean;
import javax.faces.bean.ViewScoped;
import javax.faces.model.SelectItem;


@ManagedBean
@ViewScoped
public class FindAllBean extends com.xpert.faces.bean.FindAllBean {

    /**
     * model statico, ideal para classes que nao sofrem alteracao de
     * restrictions
     */
    private static final Map<Class, ClassModel> MODEL = new HashMap<Class, ClassModel>();
    
    /**
     * model nao statico, ideal para classes que sofrem alteracao de
     * restrictions
     */
    private Map<Class, ClassModel> model = new HashMap<Class, ClassModel>();

    public FindAllBean() {
        this.model.putAll(MODEL);
    }

    static {
        put(Permissao.class, "descricao");
        put(Perfil.class, "descricao");
        put(Usuario.class, "nome");
        put(SituacaoUsuario.class, "descricao");
        put(TipoAssuntoEmail.class, "descricao");
        put(TipoRecuperacaoSenha.class, "descricao");
    }

    public static void put(Class entity, String order) {
        MODEL.put(entity, new ClassModel(order));
    }

    public static void put(Class entity, Restriction restriction, String order) {
        MODEL.put(entity, new ClassModel(order, restriction, order));
    }

    public static void put(Class entity, List<Restriction> restrictions, String order) {
        MODEL.put(entity, new ClassModel(order, restrictions, order));
    }

    @Override
    public Map<Class, ClassModel> getClassModel() {
        return model;
    }

    /**
     * Adicionar aqui as entidades que devem ser filtradas por empresa
     *
     * @param entity
     */
    public void addRestriction(Class entity) {
         //Adicionar aqui as entidades
         //Exemplo: addRestriction(TipoProduto.class, entity, "nome");
    }

    public void addRestriction(Class currentEntity, Class entity, String label) {
        if (entity.equals(currentEntity)) {
            //considerando que o nome do campo eh "empresa" em todas as entidades
            Restriction restriction = new Restriction("empresa", SessaoUtils.getEmpresa());
            getClassModel().put(entity, new ClassModel(label, restriction, label));
        }
    }

    /**
     * metodo sobrescrito para adicionar restricao da entidade
     *
     * @param clazz
     * @return
     */
    @Override
    public List getFromClass(Class clazz) {
        addRestriction(clazz);
        return super.getFromClass(clazz);
    }

    /**
     * metodo sobrescrito para adicionar restricao da entidade
     *
     * @param clazz
     * @return
     */
    @Override
    public SelectItem[] getSelect(Class clazz) {
        addRestriction(clazz);
        return super.getSelect(clazz);
    }

}
```

Nessa classe o que vai mais importante são os seguintes trechos:

**1** - O bloco `static`, nesse trecho adicionar as classes que **não possuem** da restrição de empresa

**2** - O método `addRestriction(Class entity)`, aqui serão adicionados as entidades que **possuem** restrição de empresa. 

Exemplo: 

```java
addRestriction(TipoProduto.class, entity, "nome"); 
```

Onde o parâmetro `nome` é o campo utilizado para ordenação e para exibição.


## Criando os CRUDs que utilizarão a empresa

Até agora o que foi feito, basicamente foi para configurar o projeto para a estrutura multi-empresa, agora com o projeto configurado, já podemos criar os nossos CRUDs.

### Classes Modelo

Para esse exemplo iremos criar 2 classes modelo para testar o nosso multi-empresa, as classes `TipoProduto.java` e `Produto.java`, ambas as classes possuirão o atributo `empresa`, sendo assim cada empresa terá seus tipos de produto e seus respectivos produtos, de maneira uma empresa não veja os produtos de outra empresa.

As classes serão criadas no pacote `modelo.produto`.

Classe `TipoProduto.java`:

```java
package br.com.xpertsistemas.loja.modelo.produto;

import br.com.xpertsistemas.loja.modelo.controleacesso.*;
import java.io.Serializable;
import javax.persistence.*;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;
import org.hibernate.validator.constraints.NotBlank;

@Entity
public class TipoProduto implements Serializable {

    @Id
    @SequenceGenerator(name = "TipoProduto", allocationSize = 1, sequenceName = "tipoproduto_id_seq")
    @GeneratedValue(generator = "TipoProduto")
    private Long id;

    @Size(max = 200)
    @NotBlank
    private String nome;
    
    @NotNull
    @ManyToOne
    private Empresa empresa;

    public TipoProduto() {
    }

    //gerar os getters e setters pela IDE
    //sobrescrever o equals e hashcode, marcando apenas o campo "id"

    @Override
    public String toString() {
        return nome;
    }

}
```

Classe `Produto.java`:

```java
package br.com.xpertsistemas.loja.modelo.produto;

import br.com.xpertsistemas.loja.modelo.controleacesso.*;
import java.io.Serializable;
import javax.persistence.*;
import javax.validation.constraints.Size;
import org.hibernate.validator.constraints.NotBlank;

@Entity
public class Produto implements Serializable {

    @Id
    @SequenceGenerator(name = "Produto", allocationSize = 1, sequenceName = "produto_id_seq")
    @GeneratedValue(generator = "Produto")
    private Long id;

    @Size(max = 200)
    @NotBlank
    private String nome;
    
    @ManyToOne
    private TipoProduto tipoProduto;

    @ManyToOne
    private Empresa empresa;

    public Produto() {
    }

    //gerar os getters e setters pela IDE
    //sobrescrever o equals e hashcode, marcando apenas o campo "id"

    @Override
    public String toString() {
        return nome;
    }

}
```

### Passo a passo da geração dos CRUDs

Após criar classe as classes modelo `TipoProduto.java` e `Produto.java`, deve-se gerar o CRUD a partir do **maker**, para isso utilize o tutorial [Passo a passo da geração de classes](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#passo-a-passo-da-gera%C3%A7%C3%A3o-de-classes-via-componente-swing).

Nesse exemplo será utilizado o pacote produto, assim como o modelo.produto, será criado o `mb.produto`, `bo.produto`, `dao.produto`, `dao.produto.impl` e em páginas web a pasta `view/produto`.

Com o CRUD gerado, deve-se seguir os passos abaixo para que as entidades sejam filtradas por empresa:

**1** - Sobrescrever o método `init()` do **MB** para que seja verificado se o objeto atual pertence a empresa do usuário logado

**2** - Sobrescrever o método `getDataModelRestrictions()` do **MB** para que ele retorne as restrições da empresa atual

**3** - Sobrescrever o método `save(Objeto objeto)` do **BO** para setar a empresa ao salvar um novo registro

**4** - Apagar as referências de empresa nos XHTML:

|Nome do XHTML | Descrição |
|--------------|-----------|
`formCreate{entidade}.xhtml ` | Nesse caso o `h:selectOneMenu` gerado para empresa não é necessário, pois a empresa será setada no BO)
`list{entidade}.xhtml` | Aqui não faz muito sentido lista a empresa
`detail{entidade}.xhtml` | Aqui não faz muito sentido lista a empresa, já que é a da sessão

`Observação:` Para facilitar esse passo, basta pesquisar pelo atributo `empresa` nos XHTML, exemplo PessoaMB, basta pequisar por `#{pessoaMB.entity.empresa}` e no listPessoa.xhtml a coluna que possui `#{pessoa.empresa}`

**5** - Adicionar a entidade no método `addRestriction(Class entity)` do `FindAllBean.java`

Lembre-se desses passos, eles são importantes para as futuras gerações de CRUD que possuem restrição por empresa.

### Geração do CRUD de TipoProduto.java

Seguindo os passos acima, essas alterações para o CRUD de `TipoProduto.java`:

**1** - Sobrescrever o método `init()` do `TipoProdutoMB.java` para que seja verificado se o objeto atual pertence a empresa do usuário logado:

```java
@Override
public void init() {
	//se nao for super usuario verificar se o objeto atual eh o da empresa atual
	if (!SessaoUtils.isSuperUsuario()) {
		//caso a empresa da sessao seja diferente do objeto atual, limpar o objeto
		if (getEntity() != null && !SessaoUtils.getEmpresa().equals(getEntity().getEmpresa())) {
			setEntity(new TipoProduto());
		}
	}
}
```

**2** - Sobrescrever o método `getDataModelRestrictions()` do `TipoProdutoMB.java` para que ele retorne as restrições da empresa atual:

```java
@Override
public List<Restriction> getDataModelRestrictions() {
	//apenas os objetos da empresa atual
	Restrictions restrictions = new Restrictions();
	restrictions.add("empresa", SessaoUtils.getEmpresa());
	return restrictions;
}
```

**3** - Sobrescrever o método `save(TipoProduto tipoProduto)` do `TipoProdutoBO.java` para setar a empresa ao salvar um novo registro:

```java
@Override
public void save(TipoProduto tipoProduto) throws BusinessException {
	if(tipoProduto.getId() == null){
		tipoProduto.setEmpresa(SessaoUtils.getEmpresa());
	}
	super.save(tipoProduto); 
}
```

**4** - Apagar as referências de empresa nos XHTML:

1. formCreateTipoProduto.xhtml
1. listTipoProduto.xhtml
1. detailTipoProduto.xhtml

**5** - Adicionar a entidade no método `addRestriction(Class entity)` do `FindAllBean.java`:

```java
addRestriction(TipoProduto.class, entity, "nome");
```

### Geração do CRUD de Produto.java

Seguindo os mesmos passo de `TipoProduto.java`, para alterar o CRUD de `Produto.java`:

**1** - Sobrescrever o método `init()` do `ProdutoMB.java` para que seja verificado se o objeto atual pertence a empresa do usuário logado:

```java
@Override
public void init() {
	//se nao for super usuario verificar se o objeto atual eh o da empresa atual
	if (!SessaoUtils.isSuperUsuario()) {
		//caso a empresa da sessao seja diferente do objeto atual, limpar o objeto
		if (getEntity() != null && !SessaoUtils.getEmpresa().equals(getEntity().getEmpresa())) {
			setEntity(new Produto());
		}
	}
}
```

**2** - Sobrescrever o método `getDataModelRestrictions()` do `ProdutoMB.java` para que ele retorne as restrições da empresa atual:

```java
@Override
public List<Restriction> getDataModelRestrictions() {
	//apenas os objetos da empresa atual
	Restrictions restrictions = new Restrictions();
	restrictions.add("empresa", SessaoUtils.getEmpresa());
	return restrictions;
}
```

**3** - Sobrescrever o método `save(Produto produto)` do `ProdutoBO.java` para setar a empresa ao salvar um novo registro:

```java
@Override
public void save(Produto produto) throws BusinessException {
	if(produto.getId() == null){
		produto.setEmpresa(SessaoUtils.getEmpresa());
	}
	super.save(produto); 
}
```

**4** - Apagar as referências de empresa nos XHTML:

1. formCreateProduto.xhtml
1. listProduto.xhtml
1. detailProduto.xhtml

**5** - Adicionar a entidade no método `addRestriction(Class entity)` do `FindAllBean.java`:

```java
addRestriction(Produto.class, entity, "nome");
```

### Executando o projeto

Após todos os passos acima feitos, basta executar o projeto e testar as funcionalidades. Segue alguns possíveis testes:

* Cadastrar algum perfil padrão para os usuários
* Cadastrar mais de uma empresa
* Cadastrar diferentes usuários para cada empresa
* Logar no sistema com os diferentes usuários e cadastrar tipos de produto e produtos e verificar se o usuário só visualiza da sua respectiva empresa