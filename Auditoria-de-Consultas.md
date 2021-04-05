- [Introdução](#introdu%C3%A7%C3%A3o)
- [Modelo de dados - AbstractQueryAuditing](#modelo-de-dados---abstractqueryauditing)
- [Configuração](#configura%C3%A7%C3%A3o)
- [Criação da classe QueryAudit](#cria%C3%A7%C3%A3o-da-classe-queryaudit)
- [Criação do QueryAuditPersister](#cria%C3%A7%C3%A3o-do-queryauditpersister)
- [Criação do QueryAuditPersisterFactoryImpl](#cria%C3%A7%C3%A3o-do-queryauditpersisterfactoryimpl)
- [Configuração do xpert-config.xml](#configura%C3%A7%C3%A3o-do-xpert-configxml)
- [Auditando uma consulta](#auditando-uma-consulta)
  - [Auditoria utilizando o QueryBuilder](#auditoria-utilizando-o-querybuilder)
  - [Auditoria utilizando o BaseBean (CRUD)](#auditoria-utilizando-o-basebean-crud)
  - [Auditoria utilizando o BaseDAO](#auditoria-utilizando-o-basedao)

## Introdução

A auditoria de consultas é uma funcionalidade do xpert-framework que permite o registro das consultas feitas às tabelas do sistema. Diferente da auditoria dos [eventos de Insert/Update/Delete](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit) a auditoria de consultas não audita todas as consultas feitas a base de dados. No fluxo padrão apenas as consultas indicadas no código devem ser "auditadas", seja através do [QueryBuilder](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder) ou do [BaseDAO](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO).

## Modelo de dados - AbstractQueryAuditing

A classe de persistência é a `AbstractQueryAuditing`, nela os seguintes campos estão disponíveis:

| Campo | Tipo | Descrição |
|---|---|---|
| entity | String | Nome da entidade/tabela onde a consulta foi realizada (cláusula FROM do SELECT) |
| startDate | java.util.Date | Data/Hora de início da consulta |
| endDate |  java.util.Date | Data/Hora do fim da consulta |
| timeMilliseconds | Long | Tempo em milisegundos decorrido da consulta (endDate - startDate ) |
| identifier | Long | Idenficador da entidade (apenas em consultas por ID do "findById") |
| ip | String | IP de onde partiu a requisição |
| sqlQuery | String | SQL que a consulta gerou |
| sqlParameters| String | Parâmetros da consulta em formato JSON seguindo o padrão |
| maxResults | Integer | Valor máximo de resultados extraídos na consulta (consulta paginada) |
| firstResult| Integer | Primeiro resultado extraído na consulta (consulta paginada) |
| paginatedQuery| boolean |  Indica se a consulta é paginada |
| hasQueryParameter| boolean |  Indica se a consulta têm parâmetros |
| parametersSize | Integer |  Quantidade de parâmetros da consulta |
| auditingType| QueryAuditingType |  Tipo de auditoria, os valores possíveis são `FIND_BY_ID` (consulta pode id), `QUERY` (query JPA) e `NATIVE_QUERY` (query nativa) |

## Configuração

## Criação da classe QueryAudit 

O exemplo a seguir mostra o básico da classe, sendo adicionado apenas o objeto user, que seria simulado o usuário logado de uma aplicação, mais atributos também podem ser adicionados:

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

Os métodos `getSqlStringMaxSize` e `getParametersMaxSize` indicam o tamanho máximo das colunas `sqlQuery` e `sqlParameters` respectivamente, para que esse tamanho seja ilimitado, é necessário que:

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
2. Alterar no banco de dados para um tipo compatível ilimitado (exemplo no postgres é `text` e oracle é `clob` ).  

## Criação do QueryAuditPersisterFactoryImpl

Essa classe vai ser responsável por criar o `QueryAuditPersister` (criado anteriomente). O exemplo abaixo cria o `ManagedBean` dinamicamente a partir do CDI:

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

-- TODO

### Auditoria utilizando o BaseBean (CRUD)

-- TODO

### Auditoria utilizando o BaseDAO

-- TODO



