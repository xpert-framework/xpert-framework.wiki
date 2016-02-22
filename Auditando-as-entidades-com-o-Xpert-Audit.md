- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#introdu%C3%A7%C3%A3o)
- [AbstractAuditng - Classe que representa uma auditoria](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#abstractauditng---classe-que-representa-uma-auditoria)
 - [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#introdu%C3%A7%C3%A3o-1)
 - [Atributos](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#atributos)
 - [Configuração](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#configura%C3%A7%C3%A3o)
 - [Exemplo de uma implementação](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#exemplo-de-uma-implementa%C3%A7%C3%A3o)
- [AbstractMetadata - Classe que representa os metadados](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#abstractmetadata---classe-que-representa-os-metadados)
 - [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#introdu%C3%A7%C3%A3o-2)
 - [Atributos](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#atributos-1)
 - [Configuração](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#configura%C3%A7%C3%A3o-1)
 - [Exemplo de uma implementação](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#exemplo-de-uma-implementa%C3%A7%C3%A3o-1)
- [Listener para a auditar um objeto](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#listener-para-a-auditar-um-objeto)
 - [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#introdu%C3%A7%C3%A3o-3)
 - [Configuração](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#configura%C3%A7%C3%A3o-2)
 - [Exemplo de uma implementação](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#exemplo-de-uma-implementa%C3%A7%C3%A3o-2)
- [Auditando uma entidade](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#auditando-uma-entidade)
 - [Auditar um Insert](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#auditar-um-insert)
 - [Auditar um Update](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#auditar-um-update)
 - [Auditar um Delete](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#auditar-um-delete)
 - [BaseDAOImpl do xpert-framework e sua auditoria](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#basedaoimpl-do-xpert-framework-e-sua-auditoria)
- [Exibindo a auditoria de uma determinada entidade](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#exibindo-a-auditoria-de-uma-determinada-entidade)
- [Internacionalizar valores dos campos na Auditoria](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#internacionalizar-valores-dos-campos-na-auditoria)
- [Ignorar auditoria de uma classe ou de um atributo](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#ignorar-auditoria-de-uma-classe-ou-de-um-atributo)
- [Acessando alterações do objeto com o AuditContext](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#acessando-altera%C3%A7%C3%B5es-do-objeto-com-o-auditcontext)
- [Criando o audit em um banco de dados diferente](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#criando-o-audit-em-um-banco-de-dados-diferente)
 - [Configuração](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#configura%C3%A7%C3%A3o-3)
 - [Criando os artefatos necessários para o novo audit-entity-manager-factory](https://github.com/xpert-framework/xpert-framework/wiki/Auditando-as-entidades-com-o-Xpert-Audit#criando-os-artefatos-necess%C3%A1rios-para-o-novo-audit-entity-manager-factory)


## Introdução
O objetivo desse módulo do framework é auditar as entidades na inserção, atualização e exclusão. As classes de auditoria seguem o seguinte modelo:

[[images/audit-diagrama-classe.png]]

## AbstractAuditng - Classe que representa uma auditoria

### Introdução

Esta classe representa uma auditoria feita para uma entidade. Caso um evento que gera auditoria ocorra, um objeto deste tipo será criado, por exemplo, cada inserção gera um **Auditing**, assim como atualização e exclusão. Por exemplo, ao se salvar um objeto da classe City.java seria criado um registro da seguinte maneira:

[[images/audit-insert.png]]
 
### Atributos

Atributo/Método | Tipo | Descrição
----------------|------|----------
entity | String	| Representa a entidade atual a ser auditada. Caso a anotação `@Table` esteja presente, o valor dela é usado, caso a anotação `@Entity` esteja com valor definido este é usado, caso contrário usa-se o nome simples da classe.
eventDate | java.util.Date | Data da auditoria.
identifier | Long | Identificador do objeto auditado.
auditingType | AuditingType | Enum que representa o tipo de auditoria (insert, update ou delete)
Ip | String | O ip da máquina que realizou o evento, é obtido através do método `FacesUtils.getIp()`
getId() | Object | Retorna o id do registro atual de auditoria
getMetadatas() | java.util.List	| Retorna uma lista de metadados da auditoria atual
getUserName() | String | Método que retorna o usuário da auditoria, este método é usado no componente de auditoria.
setMetadatas() | void | Seta uma lista de metadados da auditoria atual.

### Configuração

A implementação dessa classe deve ser declarada no arquivo **xpert-config.xml** (mais detalhes sobre este arquivo na seção [Configurando o xpert-config.xml](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml)) através da tag **auditing-impl**.

### Exemplo de uma implementação

O exemplo a seguir mostra o básico da classe, sendo adicionado apenas o objeto user, que seria simulado o usuário logado de uma aplicação, mais atributos também podem ser adicionados.

```java
@Entity
public class Auditing extends AbstractAuditing implements Serializable {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;
    
    @ManyToOne
    private Person user;
    
    @OneToMany(cascade = CascadeType.ALL, mappedBy = "auditing")
    private List<Metadata> metadatas;

    @Override
    public Long getId() {
        return id;
    }
    public Person getUser() {
        return user;
    }
    public void setId(Long id) {
        this.id = id;
    }
    public void setUser(Person user) {
        this.user = user;
    }
    @Override
    public List getMetadatas() {
        return metadatas;
    }
    @Override
    public void setMetadatas(List metadatas) {
        this.metadatas = metadatas;
    }
    @Override
    public String getUserName() {
        if(user != null){
            return user.getName();
        }
        return "";
    }
}
```

## AbstractMetadata - Classe que representa os metadados

### Introdução

Quando um registro de auditoria é criado ele pode está vinculado a metadados, que são basicamente os valores dos campos naquele momento. Por exemplo a classe ao se salvar um objeto da Classe `City.java` será salvo os metadados da seguinte maneira:

[[images/audit-metadata.png]]
 
### Atributos

Atributo/Método | Tipo | Descrição
----------------|------|----------
field |	String | Representa o campo que foi auditado.
oldValue | String | Representa o valor original do registro auditado, para inserção esse valor é vazio.
newValue | String | Representa o valor novo do registro auditado.
entity | String	| Nome da classe do tipo auditado quando este se refere a um objeto complexo.
newIdentifier | Long | Novo Identificador da entidade do campo auditado quando este é um objeto complexo.
oldIdentifier | Long | Identificador original da entidade do campo auditado quando este é um objeto complexo.
getId()	| Object | Retorna o id do registro atual do metadado.
getAuditing() | AbstractAuditing | Retorna o registro de auditoria para o metadado.
getMaxSizeValues() | Integer | Retorna o tamanho máximo que deve ser inserido nos campos `oldValue` e `newValue`. Por padrão retorna null, ou seja, sem tamanho definido.

Lembre-se ao deixa-lo sem tamanho definido é necessário mudar as colunas `oldValue` e `newValue` para um tipo sem limite de tamanho, como o "text" do PostgreSQL e o "clob" do Oracle.

### Configuração

A implementação dessa classe deve ser declarada no arquivo **xpert-config.xml** (mais detalhes sobre este arquivo na seção [Configurando o xpert-config.xml](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml)) através da tag **metadata-impl**.

### Exemplo de uma implementação

O exemplo a seguir mostra o básico da classe onde o atributo auditing é do tipo Auditing, mostrado na seção anterior.

```java
@Entity
public class Metadata extends AbstractMetadata{
    
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;
    
    @ManyToOne
    private Auditing auditing;

    @Override
    public Long getId() {
       return id;
    }

    @Override
    public AbstractAuditing getAuditing() {
        return auditing;
    }

    @Override
    public void setAuditing(AbstractAuditing auditing) {
        this.auditing = (Auditing) auditing;
    }
}
```

## Listener para a auditar um objeto

### Introdução

Em uma aplicação real uma auditoria deve-se indicar o usuário que realizou a operação, o xpert-framework deixa de maneira genérica essa parte. Para isso é disponibilizado a classe **AbstractAuditingListener**, através dela o  projeto pode ter uma implementação própria e nela fazer sua lógica.

### Configuração

A implementação dessa classe deve ser declarada no arquivo **xpert-config.xml** (mais detalhes sobre este arquivo na seção [Configurando o xpert-config.xml](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml)) através da **tag auditing-listener**.

### Exemplo de uma implementação

O exemplo a seguir se baseia na implementação do tipo Auditing, mostrado na seção anterior. O método `SessionUtils.getUser()` é apenas um exemplo, nesse trecho deve ser feita a lógica para setar o usuário.

```java
public class AuditingListenerImpl implements AbstractAuditingListener {

    @Override
    public void onSave(AbstractAuditing abstractAuditing) {
        Auditing auditing = (Auditing)abstractAuditing;
        //example, set here the current user
        auditing.setUser(SessionUtils.getUser());
    }
}
```

## Auditando uma entidade

Para auditar uma entidade deve-se chamar a classe **Audit** (`com.xpert.audit`). Esta classe possui os métodos para auditar a inserção, atualização e exclusão da entidade.

### Auditar um Insert

Deve ser chamado após o método de salvar objeto.

```java
public void save(T object) {
    getEntityManager().persist(object);
    new Audit(getEntityManager()).insert(object);
}
```

### Auditar um Update

Deve ser chamado antes de o objeto ser persistido. O exemplo abaixo mostra como usar dentro de um método que utiliza o `merge()` do JPA, já verificando se é um objeto novo ou um a ser atualizado:

```java
public T merge(T object) {
    boolean persisted = object.getId() != null;
    if (persisted == true) {
        new Audit(getEntityManager()).update(object);
    }
    object = (T) getEntityManager().merge(object);
    if (persisted == false) {
        new Audit(getEntityManager()).insert(object);
    }
    return object;
}
```

### Auditar um Delete

Deve ser chamado antes de se deletar a entidade. O exemplo abaixo utiliza o método `remove()` do EntityManager:

```java
public void remove(Object object){  
    new Audit(getEntityManager()).delete(object);
    getEntityManager().remove(object);
}
```

### BaseDAOImpl do xpert-framework e sua auditoria

O DAO **BaseDAOImpl** (`com.xpert.persistence.dao`) do xpert-framework por padrão usa auditoria ao salvar ou deletar o objeto e o pode ser chamado a partir dos seguintes métodos:

```java
public void save(T object);
public T merge(T object);
public void saveOrUpdate(T object);
public void update(T object);
public void saveOrMerge(T object);
public void delete(Object id) throws DeleteException;
public void remove(Object object) throws DeleteException;
```

Para indicar se a entidade deve ou não ser auditada pode se chamar os métodos (o parâmetro audit indica se deve ser auditado):

```java
public void save(T object, boolean audit);
public void saveOrUpdate(T object, boolean audit);
public void saveOrMerge(T object, boolean audit);
public void update(T object, boolean audit);
public void delete(Object id, boolean audit) throws DeleteException;
public void remove(Object object, boolean audit) throws DeleteException;
public T merge(T object, boolean audit);
```

## Exibindo a auditoria de uma determinada entidade

O xpert-framework disponibiliza o componente `audit` e `auditDelete` para que a auditoria seja visualizada na tela através de componentes JSF e Primefaces. 

Para realizar a consulta da auditoria o xpert-framework precisa que seja definido o EntityManagerFactory e que seja devidamente configurado, isso pode ser visto na sessão Configurando o EntityManagerFactory.
Ambos os componentes estão acessíveis através do seguinte namespace:
Para exibir a auditoria de um determinado objeto:

```xml
<x:audit for="#{personMB.person}"/>  
```

Para exibir as exclusões de uma determinada classe de uma entidade:

```java
<x:auditDelete for="#{personMB.personClass}"/>  
```

O objeto personClass acima deve retornar um `java.lang.Class`.

## Internacionalizar valores dos campos na Auditoria

Por padrão ao ser auditado um objeto o seu metadata é igual ao nome do campo no java (pego via reflection). Assim a classe “Person.java” que possui o atributo “name” ao ser auditada criaria uma metadata com o campo nome.

A regra para exibição desse valor internacionalizado segue o padrão de internacionalização do [BeanValidator](https://github.com/xpert-framework/xpert-framework/wiki/i18n-do-BeanValidation) do xpert-framework. Para o exemplo citado, bastaria colocar no bundle o seguinte valor:

```properties
person.name=Nome
person.fullName=Nome Completo
```

É necessário informar no arquivo xpert-config.xml a localização do bundle, conforme visto na sessão de configuração:
```xml
<xpert-config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <resource-bundle>bundles.messages</resource-bundle>
</xpert-config>
```

## Ignorar auditoria de uma classe ou de um atributo

É possível ignorar auditoria para uma determinada classe ou atributo usando a anotação `@NotAudited` (`com.xpert.audit`), por padrão campos anotados com `@Transient` (`javax.persistence`) também não são auditados.
Exemplo de como ignorar auditoria de uma classe:

```java
import com.xpert.audit.NotAudited;

@NotAudited
public class City {
    
}
```

Exemplo de como ignorar um atributo específico (nesse caso o atributo code será ignorado na auditoria):

```java
import com.xpert.audit.NotAudited;

public class City {
    private Long id;
    private String name;
    @NotAudited
    private String code;
}
```

## Acessando alterações do objeto com o AuditContext

Caso um objeto tenha sido alterado, é possível acessar essas alterações através da classe AuditContext.
O **AuditContext** dura apenas a requisição (request-scope), após isso ele é descartado, já que a idéia é ter um acesso rápido nas últimas alterações. Sua instância pode ser acessada da seguinte maneira:

```java
AuditContext auditContext = AuditContext.getCurrentInstance();
```

Para que os valores sejam salvos no `request-scope` é necessário chamar o método `setActive`, como mostrado abaixo:

```java
AuditContext context = AuditContext.getCurrentInstance();
context.setActive(true);
```

Para acessar a última auditoria:

```java
AbstractAuditing auditing = AuditContext.getCurrentInstance().getAuditing(object);
```

Para acessar os metadados da última auditoria:

```java
List<Metadata> metadatas = AuditContext.getCurrentInstance().getMetadata(person);
```
 
O exemplo abaixo mostra como acessar a lista de metadados após realizar um merge no objeto:

```java
@EJB
private PersonDAO personDAO;
 
public void save(Person person){
        //salvando
        personDAO.merge(person);
 
        //acessando o audit context
        AuditContext auditContext = AuditContext.getCurrentInstance();
        if(auditContext != null ){
            List<AbstractMetadata> metadatas = auditContext.getMetadata(person);
            if(metadatas != null){
                for(AbstractMetadata metadata : metadatas){
                    System.out.println("Campo: "+metadata.getFieldName());
                    System.out.println("Valor Antes: "+metadata.getOldValue());
                    System.out.println("Valor Depois: "+metadata.getNewValue());
                }
            }
        }
}
```

## Criando o audit em um banco de dados diferente

### Configuração

As tabelas de auditoria tem uma tendência a crescer muito, pois são 2 tabelas que concentram todas as entidades, assim em alguns casos existe a necessidade de se manter as tabelas em um banco de dados separado (em um `persistence-unit` diferente por exemplo).

Por padrão o ele irá pegar do `entityManager` definido no [xpert-config.xml](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml#configurando-o-entitymanagerfactory), e para mudar é necessário adicionar a tag `audit-entity-manager-factory` (a partir do _xpert-framework-1.8.3_), como mostrado abaixo:

```xml
<audit-entity-manager-factory>br.com.xpert.projeto.application.AuditEntityManagerFactoryImpl</audit-entity-manager-factory>
```

Abaixo o **xpert-config.xml** completo:

```xml
<xpert-config>
    <auditing>
        <auditing-impl>br.com.xpert.projeto.modelo.audit.Auditing</auditing-impl>
        <metadata-impl>br.com.xpert.projeto.modelo.audit.Metadata</metadata-impl>
        <auditing-listener>br.com.xpert.projeto.application.AuditingListenerImpl</auditing-listener>
    </auditing>
    <entity-manager-factory>br.com.xpert.projeto.application.EntityManagerFactoryImpl</entity-manager-factory>
    <audit-entity-manager-factory>br.com.xpert.projeto.application.AuditEntityManagerFactoryImpl</audit-entity-manager-factory>
    <resource-bundle>bundles.messages</resource-bundle>
</xpert-config>
```

### Criando os artefatos necessários para o novo audit-entity-manager-factory

A classe `AuditEntityManagerFactoryImpl` é muito parecida com a `EntityManagerFactoryImpl` mostrada [aqui](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml#configurando-o-entitymanagerfactory), abaixo um exemplo de implementação:

```java
import com.xpert.EntityManagerFactory;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.naming.InitialContext;
import javax.naming.NamingException;
import javax.persistence.EntityManager;

public class AuditEntityManagerFactoryImpl implements EntityManagerFactory {

    private static final Logger logger = Logger.getLogger(AuditEntityManagerFactoryImpl.class.getName());
    /**
     * essa referencia deve estar declarada no web.xml
     */
    private static final String ENTITY_MANAGER_REF_NAME = "java:comp/env/persistence/auditEntityManager";

    @Override
    public EntityManager getEntityManager() {
        InitialContext ctx;
        try {
            ctx = new InitialContext();
            EntityManager entityManager = (EntityManager) ctx.lookup(ENTITY_MANAGER_REF_NAME);
            return entityManager;
        } catch (NamingException ex) {
            logger.log(Level.SEVERE, null, ex);
        } catch (Exception ex) {
            logger.log(Level.SEVERE, null, ex);
        }
        return null;
    }
}
```

Criando a nova unidade de persistência no arquivo **persistence.xml**:

```xml
<persistence-unit name="auditPU" transaction-type="JTA">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <jta-data-source>jdbc/auditDS</jta-data-source>
        <class>br.com.xpert.projeto.modelo.audit.Auditing</class>
        <class>br.com.xpert.projeto.modelo.audit.Metadata</class>        
        <exclude-unlisted-classes>true</exclude-unlisted-classes>        
        <properties>
            <property name="hibernate.hbm2ddl.auto" value="update"/>
            <property name="hibernate.show_sql" value="true"/>
            <property name="hibernate.transaction.jta.platform" value="org.hibernate.service.jta.platform.internal.SunOneJtaPlatform" />
        </properties>
</persistence-unit>
```

Criando a referência no **web.xml**:

```xml
<persistence-context-ref>
   <persistence-context-ref-name>persistence/auditEntityManager</persistence-context-ref-name>
   <persistence-unit-name>auditPU</persistence-unit-name>
</persistence-context-ref>
```

No caso do projeto do _archetype_ é importante destacar que a classe `Auditing.java` possui um `@ManyToOne` de `Usuario.java`, porém usuário estará em outro banco de dados, assim essa referência será substituída pelo nome do usuário (String).

Na classe `Auditing.java` o atributo "usuario" deve ficar assim (também mudar os getters e setters):

```java
private String usuario;
```

E o método `getUserName()` deve ficar assim:

```java
@Override
public String getUserName() {
    return usuario;
}
```

Com a mudança do atributo usuario no projeto do archetype ainda é necessário mudar o `AuditingListenerImpl`, o método `onSave()` deve ficar assim:

```java
@Override
public void onSave(AbstractAuditing abstractAuditing) {
	Auditing auditing = (Auditing) abstractAuditing;
	if (FacesContext.getCurrentInstance() != null) {
		SessaoUsuarioMB sessaoUsuarioMB = FacesUtils.getBeanByEl("#{sessaoUsuarioMB}");
		if (sessaoUsuarioMB != null) {
			Usuario usuario = sessaoUsuarioMB.getUser();
			if (usuario != null) {
				auditing.setUsuario(usuario.getNome());
			}
		}
	}
}
```

Lembrando que lidar com mais de um banco é necessário que o dataSource seja do tipo `XADataSource`, então isso deve ser mudado também. Abaixo segue um exemplo do `glassfish-resources.xml` com os 2 data sources:

```xml
<resources>
    <!-- 
    DataSource principal
    -->
    <jdbc-resource enabled="true" jndi-name="jdbc/projetoDS" object-type="user" pool-name="projeto">
        <description/>
    </jdbc-resource>
    <jdbc-connection-pool name="projeto"  
                          datasource-classname="org.postgresql.xa.PGXADataSource" 
                          res-type="javax.sql.XADataSource">
        <property name="User" value="postgres"></property>
        <property name="DatabaseName" value="teste-audit"></property>
        <property name="Password" value="postgres"></property>
        <property name="Ssl" value="false"></property>
        <property name="ServerName" value="localhost"></property>
    </jdbc-connection-pool>
    
    <!-- 
    DataSource do audit
    -->
    <jdbc-resource enabled="true" jndi-name="jdbc/auditDS" object-type="user" pool-name="audit">
        <description/>
    </jdbc-resource>
    <jdbc-connection-pool name="audit"  
                          datasource-classname="org.postgresql.xa.PGXADataSource" 
                          res-type="javax.sql.XADataSource">
        <property name="User" value="postgres"></property>
        <property name="DatabaseName" value="audit-db"></property>
        <property name="Password" value="postgres"></property>
        <property name="Ssl" value="false"></property>
        <property name="ServerName" value="localhost"></property>
    </jdbc-connection-pool>
    
</resources>
```

**Observação:** ao usar a combinação XADataSource com o banco de dados postgres, o seguinte erro aconteceu:  

```
org.postgresql.util.PSQLException: ERRO: transação preparada com identificador "3213211_BQAAAGrtvA5Kb25ueVdpbGxlci1QQyxzZXJ2ZXIsUDEwMA==_Sm9ubnlXaWxsZXItUEMsc2VydmVyLFAxMDAsAA==" não existe
```  

Para solucionar esse foi necessário mudar dentro do arquivo **postgresql.conf** a propriedade **max_prepared_transactions**, como mostrado abaixo:

```
#zero disables the feature
max_prepared_transactions=20
```




 