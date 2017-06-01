- [Classe de negócio - AbstractBusinessObject](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#classe-de-neg%C3%B3cio---abstractbusinessobject)
 - [Estrutura de um BusinessObject](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#estrutura-de-um-businessobject)
 - [Principais métodos da classe](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#principais-m%C3%A9todos-da-classe)
- [ManagedBean (Controller) - AbstractManagedBean](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#managedbean-controller---abstractmanagedbean)
 - [Estrutura de um ManagedBean](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#estrutura-de-um-managedbean)
 - [Principais métodos da classe](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs#principais-m%C3%A9todos-da-classe-1)


## Classe de negócio - AbstractBusinessObject

Classe genérica de regra de negócio para facilitar a Criação de CRUDs.

### Estrutura de um BusinessObject

Exemplo de um BO para País:

```java
import com.xpert.core.crud.AbstractBusinessObject;
import com.xpert.persistence.dao.BaseDAO;
import com.xpert.core.validation.UniqueField;
import com.xpert.core.exception.BusinessException;
import java.util.ArrayList;
import java.util.List;
import javax.ejb.EJB;
import javax.ejb.Stateless;
import model.Pais;
import dao.PaisDAO;

@Stateless
public class PaisBO extends AbstractBusinessObject<Pais> {

    @EJB
    private PaisDAO paisDAO;
    
    @Override
    public PaisDAO getDAO() {
        return paisDAO;
    }

    @Override
    public List<UniqueField> getUniqueFields() {
       return new UniqueFields().add("descricao");  
    }

    @Override
    public void validate(Pais pais) throws BusinessException {
    }

    @Override
    public boolean isAudit() {
        return true;
    }

}
```

Detalhando a classe:

[[images/crud-bo.png]]
 
### Principais métodos da classe

**getUniqueFields - Definir Unicidade dos campos**

Este Método retorna uma lista de `UniqueField` com os campos que não devem ser repetidos.

Exemplo: um Estado de um País não pode conter descrição ou siglas repetidas.

```java
@Override
public List<UniqueField> getUniqueFields() {
     return new UniqueFields()
                        .add("descricao", "pais")  
                        .add("sigla", "pais");  
}
```

**isAudit - Definir se a entidade deve ser auditada**

Este método define se a entidade deve ser auditada ao se chamar o método save do BO.

```java
@Override
public boolean isAudit() {
    return true;
}
```

**validate - Validação simples de uma entidade**

Este método recebe a entidade do BO e é possível se fazer validação lançando um `BussinessException`.

Exemplo:

```java
@Override
public void validate(Pessoa pessoa) throws BusinessException {
    if (pessoa.getPerfil() == null) {
        throw new BusinessException("required.perfil");
    }
}
```

Este método recebe apenas a própria entidade, caso seja necessário passar mais objetos para a validação, deve ser feita uma sobrecarga do método, e para que o novo método criado seja chamado é necessário sobrescrever o método `save()`.

**save - Método para persistir a Entidade**

O método save da classe abstrata obedece o seguinte fluxo:

1. Chamar o método `validade()`
1. Chamar o método `validateUniqueFields()` (validação os campos definidos no getUniqueFields())
1. Chamar o método `preSave()`
1. Lançar exceção caso exista problemas na validação
1. Chamar persist caso seja um novo objeto, ou merge para atualizar um objeto do DAO.
1. Chamar o método `postSave()`


Para mudar esse fluxo ou chamar algum validate específico, o método save() deve ser sobrescrito, ou ainda sobrecarregado.

**preSave - Método chamado antes de persistir a entidade**

Este método é chamado antes de persistir a entidade

**postSave - Método chamado após de persistir a entidade**

Este método é chamado após persistir a entidade

**remove - Método excluir a entidade**

Chama o método `dao.remove()`, para excluir o objeto. Pode ser passado o próprio objeto por parâmetro, ou o id (quando este for um Number). O método remove no dao é um método que chama o `entityManager.remove()`, e assim ele considera o `cascade` mapeado na entidade.

Exemplo:
```java
public void remove() {
	try {
		pessoaBO.remove(getEntity());
	} catch (DeleteException ex) {
		FacesMessageUtils.error(XpertResourceBundle.get("objectCannotBeDeleted"));
	}
}
```

No CRUD gerado pelo **xpert-maker**, o método padrão para exclusão do registro é o `delete`, e para ele é passado o apenas o `id`, para mudar esse comportamento, basta no xhtml no botão que faz a exclusão, mudar de `delete` para `remove`, e no `f:setPropertyActionListener`, passar o `entity` e não o `id`, como mostrato abaixo:

```xml
<p:commandButton icon="ui-icon-trash" title="#{xmsg['delete']}" process="@form" update="@form" 
				 action="#{pessoaMB.remove}" >
	<f:setPropertyActionListener value="#{pessoa}" target="#{pessoaMB.entity}" />
</p:commandButton>
```

**delete - Método excluir a entidade**

Chama o método `dao.delete()`, para excluir o objeto. O delete no dao, é um método montado via JPQL que faz a exclusão. Como o delete é baseado em JPQL para fazer a exclusão ele não considera o `cascade`, caso seja necessário considerar o cascade é preferível utilizar o `remove()`.

Exemplo:

```java
public void delete() {
	try {
		pessoaBO.delete(id);
	} catch (DeleteException ex) {
		FacesMessageUtils.error(XpertResourceBundle.get("objectCannotBeDeleted"));
	}
}
```

O método delete é o método de exclusão padrão utilizado no CRUD gerado pelo **xpert-maker**.
 
## ManagedBean (Controller) - AbstractManagedBean

Managed Bean genérico para criação de CRUDs.

### Estrutura de um ManagedBean

Exemplo de um ManagedBean para País:

```java
import com.xpert.core.crud.AbstractBaseBean; 
import com.xpert.core.crud.AbstractBusinessObject;
import javax.ejb.EJB;
import javax.faces.bean.ManagedBean;
import javax.faces.bean.ViewScoped;
import bo.PaisBO; 
import model.Pais; 

@ManagedBean
@ViewScoped
public class PaisMB extends AbstractBaseBean<Pais> {

    @EJB
    private PaisBO paisBO; 

    @Override
    public PaisBO getBO() {
        return paisBO;
    }

    @Override
    public String getDataModelOrder() {
        return "descricao";
    }
}
```

Detalhando a classe:

[[images/crud-mb.png]]
 
### Principais métodos da classe

**getDataModelOrder - Definir ordenação padrão da Listagem**

Este método define a ordenação na listagem do LazyDataModel (primefaces).

Exemplo - Ordenar pelo atributo nome:

```java
@Override
public String getDataModelOrder() {
    return "nome";
}
```

Pode ainda ser definida se a ordenação é asc ou desc. Exemplo:

```java
@Override
public String getDataModelOrder() {
    return "dataCadastro DESC";
}
```

**postConstruct - Método chamado no evento @PostConstruct**

O método `postConstruct()` é chamado obedecendo o seguinte fluxo:

1. Verificar se foi enviado o campo id nos parâmetros
1. Caso seja enviado id recuperar a entidade do banco e setar como entidade atual
1. Chamado o `createDataModel()` para criar o `LazyDataModel` da entidade.
1. Chamado o método `init()`.

**init - Método chamado após o evento @PostConstruct**

Este método é chamado no `@PostConstruct`, após a entidade ser carregada.

**getDataModelRestrictions - Restringir dados do LazyDataModel**

Este método retorna uma lista de restrições que devem ser usadas ao se fazer a consulta para renderizar o dataTable da entidade.

Exemplo - retornar apenas os registros de um usuário:

```java
@Override
public List<Restriction> getDataModelRestrictions() {
    Restrictions restrictions = new Restrictions();
    restrictions.add("usuario", sessaoUsuarioMB.getUser());
    return restrictions;
}
```

**preSave e postSave - Chamar eventos antes e depois de salvar a entidade**

O método `preSave()` é chamado antes de salvar a entidade, enquanto o `postSave()` após. Esses métodos podem ser utilizados para controle de tela, por exemplo, quando salvar a entidade x, carregar a lista y. 

Lógicas complexas devem ser evitadas nesses métodos, onde o mais aconselhável é sobrescrever o método `save()` para se ter um código mais legível.

**create - Criar uma nova instância da entidade**

O método `create()` cria uma nova instância do objeto entity do Managed Bean.

**getOrderByHandler - Customizar Ordenação do dataTable no sortyBy**

Com este método é possível definir uma ordenação customizada ao se ordenar a coluna do dataTable.

Exemplo, ao clicar para ordenar a coluna number adicionar também a coluna year na ordenação:

```xml
<p:column headerText="#{msg['object.number']}" sortBy="#{object.number}">
    <h:outputText value="#{object.number}"/>
</p:column>
```

Veja que o `sortBy` da tabela está pelo campo _object.number_. Sendo assim é possível tratar essa ordernação no ManagedBean sobrescrevendo o método `getOrderByHandler` da seguinte forma:

```java
@Override
public OrderByHandler getOrderByHandler() {
    return new OrderByHandler() {
        @Override
        public String getOrderBy(String orderBy) {
            if (orderBy != null && orderBy.equals("number")) {
                return "number, year";
            }
            return orderBy;
        }
    };
}
```

Dessa forma é possível tratar as mais diversas ordenações, e para cada campo fazer uma maneira personalizada.

**getFilterByHandler - Customizar restrições dos filtros do dataTable no filterBy**

É possível manipular os filtros do filterBy do `p:column` através o método `getFilterByHandler`, para mais informações sobre o `FilterByHandler` veja no capítulo [LazyDataModelImpl - FilterByHandler](https://github.com/xpert-framework/xpert-framework/wiki/DataTable-paginado-no-banco-com-o-LazyDataModelImpl#manipulando-as-restri%C3%A7%C3%B5es-com-o-filterbyhandler).

**isLoadEntityOnPostConstruct - definir se o objeto será carregado a partir do id passado na requisição**

Por padrão este método é **true**, setando este método como false caso seja passado um id nos parâmetros (via GET) este não será carregado.

**setDialog - definir o dialog do cadastro**

Define o dialog a ser utilizado quando o método `save()` for executado, esse método é útil para se utilizar em formuçários que são provenientes de dialog, pois ao salvar o objeto esse dialog será fechado.

**getDataModelJoinBuilder - definir o dialog do cadastro**

Define os joins a serem utilizados no data model da consulta. Definir os joins pode vir a melhorar muito o desempenho da LazyDataModel.

Exemplo de uso:

```java
@Override
public JoinBuilder getDataModelJoinBuilder() {
	return new JoinBuilder("u").leftJoinFetch("u.empresa", "e");
}
```

Ao se definir o join builder é importante definir um alias, nesse exemplo acima o alias foi "u", então em outros métodos que usem as propriedades para as consultas, deve-se usar o alias também, como é o caso do `getDataModelOrder`:

```java
@Override
public String getDataModelOrder() {
	return "u.nome";
}
```

Importante! Não é aconselhado utilizar joins fetch com o listas (`@ManyToMany` ou `@OneToMany`), isso é um comportamento de frameworks orm como o hibernate, ao se fazer isso o poder a query paginada no banco é perdido, e a lista passa a ser paginada em memória.

**reloadEntity - recarregar objeto atual**

Esse método recarrega o objeto atual (`getEntity()`), através de uma nova consulta no banco de dados.
Deve ser usado para quando se quer recarregar o objeto, sincronizar novamente com o banco de dados, por exemplo.

**getDataModelLazyCountType - tipo de paginação**

Define o tipo de count do LazyDataModel, por padrão retorna o `LazyCountType.ALWAYS`. Esse método pode ser sobrescrito, por exemplo para não fazer count nas consultas paginadas:

```java
@Override
public LazyCountType getDataModelLazyCountType() {
	return LazyCountType.NONE;
}
```
Para mais informações ver a seção [LazyCountType](https://github.com/xpert-framework/xpert-framework/wiki/DataTable-paginado-no-banco-com-o-LazyDataModelImpl#definindo-quando-realizar-o-count-com-o-lazycounttype). 

**putEntityInRequest - Inserir entidade na requisição**

Este método adiciona a entidade na requisição e caso o atributo "outcome" seja definido, a página definida nele será exibida.
Um exemplo do uso desse método é na geração de CRUD, como mostrado abaixo na coluna de um dataTable:
```xml
<p:commandButton icon="ui-icon-pencil"  action="#{contaCorrenteMB.putEntityInRequest}"
				 ajax="false" title="#{xmsg['edit']}" >
     <f:setPropertyActionListener value="#{contaCorrente}" target="#{contaCorrenteMB.entity}" />
     <f:setPropertyActionListener value="createContaCorrente" target="#{contaCorrenteMB.outcome}" />
</p:commandButton>
```
Nesse exemplo a página a ser exibida é “createContaCorrente”.

**getOutcome/setOutcome - definindo a página**

Os métodos getOutcome e setOutcome, acessam e setam os valores da página a ser exibida. Essa página será usada por exemplo no método `putEntityInRequest`. 


**createDataModel - Criar o LazyDataModel**

Esse método cria novamente o `LazyDataModel` levando em consideração tudos que foi definido referente a ele: Restrictions do `getDataModelRestrictions()` , Ordenação no `getDataModelOrder()` , OrderByHandler no `getOrderByHandler()` e FilterByHandle no `getFilterByHandler()`.
