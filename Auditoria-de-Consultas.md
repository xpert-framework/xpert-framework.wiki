- [Introdução](#introdu%C3%A7%C3%A3o)
- [Modelo de dados - AbstractQueryAuditing](#modelo-de-dados---abstractqueryauditing)
- [Criação da classe QueryAudit](#cria%C3%A7%C3%A3o-da-classe-queryaudit)
- [Criação do QueryAuditPersister](#cria%C3%A7%C3%A3o-do-queryauditpersister)
- [Criação do QueryAuditPersisterFactoryImpl](#cria%C3%A7%C3%A3o-do-queryauditpersisterfactoryimpl)
- [Configuração do xpert-config.xml](#configura%C3%A7%C3%A3o-do-xpert-configxml)
- [Auditando uma consulta](#auditando-uma-consulta)
  - [Auditoria utilizando o QueryBuilder](#auditoria-utilizando-o-querybuilder)
  - [Auditoria utilizando o BaseBean (CRUD)](#auditoria-utilizando-o-basebean-crud)
  - [Auditoria utilizando o BaseDAO](#auditoria-utilizando-o-basedao)
  - [Consultas JPQL/HQL e Nativas](#consultas-jpqlhql-e-nativas)



## Introdução

A auditoria de consultas é uma funcionalidade do xpert-framework que permite o registro das consultas feitas nas tabelas do banco de dados. Diferente da auditoria dos [eventos de Insert/Update/Delete](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit) a auditoria de consultas não audita todas as consultas feitas a base de dados. No fluxo padrão apenas as consultas indicadas no código devem ser "auditadas", seja através do [QueryBuilder](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder) ou do [BaseDAO](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO).

## Modelo de dados - AbstractQueryAuditing

A classe de persistência é a `AbstractQueryAuditing`, nela os seguintes campos estão disponíveis:

| Campo | Tipo | Descrição |
|---|---|---|
| entity | String | Nome da entidade/tabela onde a consulta foi realizada (cláusula FROM do SELECT) |
| startDate | java.util.Date | Data/Hora de início da consulta |
| endDate |  java.util.Date | Data/Hora do fim da consulta |
| timeMilliseconds | Long | Tempo em milissegundos decorrido da consulta (endDate - startDate ) |
| identifier | Long | Idenficador da entidade (apenas em consultas por ID do "findById") |
| ip | String | IP de onde partiu a requisição |
| sqlQuery | String | SQL que a consulta gerou |
| sqlParameters| String | Parâmetros da consulta em formato JSON |
| maxResults | Integer | Valor máximo de resultados extraídos na consulta (consulta paginada) |
| firstResult| Integer | Primeiro resultado extraído na consulta (consulta paginada) |
| paginatedQuery| boolean |  Indica se a consulta é paginada |
| hasQueryParameter| boolean |  Indica se a consulta têm parâmetros |
| parametersSize | Integer |  Quantidade de parâmetros da consulta |
| auditingType| QueryAuditingType |  Tipo de auditoria, os valores possíveis são `FIND_BY_ID` (consulta por id), `QUERY` (query JPA) e `NATIVE_QUERY` (query nativa) |

**Especificação do JSON do sqlParameters**

O formato JSON do `sqlParameters` segue o padrão: 

```json
[
  {
    "position": "number",
    "name": "string",
    "type": "string",
    "listOfValues": "boolean",
    "value": "object"
  }
]
```

Caso os parâmetros da query sejam posicionais então o atributo `position` é preenchido. Para parâmetros nomeados o atributo `name` é preenchido. 

O atributo `listOfValues` indica se o `value` é uma lista. No caso de lista de objetos (entidades) ela segue é preenchida com o `id` (identificador da entidade) e `value` (`toString()` do objeto, como mostrado abaixo:

```json
"value": [
      {
        "id": 1,
        "value": "VALUE_1"
      },
      {
        "id": 2,
        "value": "VALUE_2"
      }
    ]  
```

## Criação da classe QueryAudit 

O exemplo a seguir mostra o básico da classe, sendo adicionado apenas o atributo `usuario` , nesse caso o usuário logado de uma aplicação. Mais atributos também podem ser adicionados:

```java
@Entity
public class QueryAuditing extends AbstractQueryAuditing implements Serializable {

    @Id
    @SequenceGenerator(name = "QueryAuditing", allocationSize = 1, sequenceName = "queryauditing_id_seq")
    @GeneratedValue(generator = "QueryAuditing")
    private Long id;

    @ManyToOne
    private Usuario usuario;

    public String getEntityName() {
        if (getEntity() != null) {
            return I18N.get(StringUtils.getLowerFirstLetter(getEntity()));
        }
        return null;
    }

    public Usuario getUsuario() {
        return usuario;
    }

    public void setUsuario(Usuario usuario) {
        this.usuario = usuario;
    }

    @Override
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    @Override
    public String getUserName() {
        if (usuario != null) {
            return usuario.getNome();
        }
        return null;
    }
}

```

## Criação do QueryAuditPersister

Para persistir a consulta no banco de dados e necessário criar uma classe que implemente o `QueryAuditPersister`, o exemplo abaixo mostra uma implementação utilizando a especificação CDI:

```java

@Default
@Named
public class QueryAuditPersisterImpl implements QueryAuditPersister {

    @EJB
    private QueryAuditingDAO queryAuditingDAO;

    @Override
    public void persist(AbstractQueryAuditing abstractQueryAuditing) {
        QueryAuditing queryAuditing = (QueryAuditing) abstractQueryAuditing;
        queryAuditing.setUsuario(SessaoUtils.getUser());
        queryAuditingDAO.save(queryAuditing, false);
    }

    @Override
    public int getSqlStringMaxSize() {
        return AbstractQueryAuditing.SQL_STRING_MAX_SIZE;
    }

    @Override
    public int getParametersMaxSize() {
        return AbstractQueryAuditing.SQL_STRING_MAX_SIZE;
    }

}

``` 

Nesse exemplo foi definido por exemplo o usuário a partir da sessão. Outros campos podem ser criados dependendo de cada regra de negócio.

Os métodos `getSqlStringMaxSize` e `getParametersMaxSize` indicam o tamanho máximo das colunas `sqlQuery` e `sqlParameters` respectivamente. O valor padrão é `AbstractQueryAuditing.SQL_STRING_MAX_SIZE` com valor `2000` caracteres, para que esse tamanho seja ilimitado, é necessário que:

1. Esses métodos retornem 0 (zero):

```java
@Override
public int getSqlStringMaxSize() {
   return 0;
}

@Override
public int getParametersMaxSize() {
   return 0;
}
```
2. Alterar no banco de dados para um tipo compatível ilimitado (por exemplo no postgres é `text` e oracle é `clob` ).  

## Criação do QueryAuditPersisterFactoryImpl

Essa classe vai ser responsável por retornar uma instância do `QueryAuditPersister` (criado anteriormente). O exemplo abaixo cria o `ManagedBean` dinamicamente a partir do CDI:

```java
public class QueryAuditPersisterFactoryImpl implements QueryAuditPersisterFactory {

    @Override
    public QueryAuditPersister getPersister() {
        CDI cdi = CDI.current();
        return (QueryAuditPersister) cdi.select(QueryAuditPersister.class).get();
    }

}
```

## Configuração do xpert-config.xml

No [xpert-config.xml](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml) é necessário informar as classes dentro de `<auditing>` nas seções `<query-auditing-impl>` e `<query-audit-persister-factory>`, como mostrado abaixo:

```xml
<xpert-config>
    <auditing>
        <auditing-impl>com.base.modelo.audit.Auditing</auditing-impl>
        <metadata-impl>com.base.modelo.audit.Metadata</metadata-impl>
        <query-auditing-impl>com.base.modelo.audit.QueryAuditing</query-auditing-impl>
        <auditing-listener>com.base.application.AuditingListenerImpl</auditing-listener>
        <query-audit-persister-factory>com.base.application.QueryAuditPersisterFactoryImpl</query-audit-persister-factory>
    </auditing> 
    <entity-manager-factory>com.base.application.EntityManagerFactoryImpl</entity-manager-factory>
    <resource-bundle>bundles.messages</resource-bundle>
</xpert-config>
```

## Auditando uma consulta

### Auditoria utilizando o QueryBuilder

No [QueryBuilder](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder) é poossível indicar que a consulta vai ser auditada através do método `audit(true)`:

```java
 dao.getQueryBuilder()
                .from(Pessoa.class)
                .audit(true);  
```

### Auditoria utilizando o BaseBean (CRUD)

Em um `ManagedBean` AbstractBaseBean do CRUD é possivel definir que as consultas sejam auditadas sobrescrvendo o método `isAuditQuery()`:
 
```java
@Override
public boolean isAuditQuery() {
   return true;
}
```

Com isso a auditoria será feita nos seguintes casos do CRUD:

- Consulta na listagem de registros, registrando o `COUNT` e o `SELECT` que o `datatable` paginado faz (operações de exportação também serão registradas pois chamam o mesmo método
- Consulta por id ao navegar para uma página de editar um registro.


### Auditoria utilizando o BaseDAO

No [BaseDAO](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO) todos os métodos de consulta possuem uma sobrecarga que recebe o parêmetro `audit` (boolean), com esse valor igual a `true` a consulta será auditada.

Abaixo alguns exemplos dos métodos:

```java
public interface BaseDAO<T> {

    public List<T> listAll(String order, boolean audit);
    
    public T find(Object id, boolean audit);
    
    public T unique(List<Restriction> restrictions, boolean audit);

    public List<T> list(List<Restriction> restrictions, boolean audit);

}
```
 
### Consultas JPQL/HQL e Nativas

Para consultas JPQL/HQL e Nativas (objecto `javax.persistence.Query` ), o BaseDAO possuim um método que retorna o `EntityManager` já com que posssui as características de auditoria:

```java
public EntityManager getEntityManager(boolean audit)

public EntityManager getEntityManagerQueryAudit()
```

Exemplo de uso:

```java

Query query = dao.getEntityManagerQueryAudit()
                .createNativeQuery("SELECT p.nome FROM pessoa p WHERE p.cpf = :cpf");
        
query.setParameter("cpf", cpf);

```




