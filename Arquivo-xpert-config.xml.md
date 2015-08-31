## Visão Geral

Esse arquivo é necessário para fazer a configuração de alguns módulos e componentes do framework.
O **xpert-config.xml** deve está localizado no diretório **WEB-INF** do projeto.
Exemplo do xpert-config utilizado no showcase:
```xml
<xpert-config>
    <auditing>
        <auditing-impl>com.xpert.showcase.audit.Auditing</auditing-impl>
        <metadata-impl>com.xpert.showcase.audit.Metadata</metadata-impl>
        <auditing-listener>com.xpert.showcase.session.AuditingListenerImpl</auditing-listener>
    </auditing>
    <entity-manager-factory>com.xpert.showcase.application.EntityManagerFactoryImpl</entity-manager-factory>
    <resource-bundle>bundles.messages</resource-bundle>
</xpert-config>
```
A seção **auditing** configura o módulo de auditoria, onde se indica a classe de auditoria (**auditing-impl**) e a classe de metadados (**metadata-impl**) e o listener para a auditoria **(auditing-listener**).
A tag **entity-manager-factory** define a classe que implementa **com.xpert.EntityManagerFactory**, que é necesária para operações onde se acessa o banco de dados.
A tag **resource-bundle** define o resource bundle a ser utilizado para a internacionalização do projeto.

## Configurando o EntityManagerFactory

Para a utilização de alguns componentes e classes utilitários do framework que fazem acesso ao banco de dados deve ser definido uma implementação da classe **com.xpert.EntityManagerFactory**, e ela deve ser colocada no xpert-config.xml, como mostrado na seção anterior.
Essa implementação só é importante caso se utilize componentes de acesso ao banco de dados, como o **initializer**, **componentes de auditoria** ou o **componente jsf do xpert-maker**.

### Exemplo de implementação

Para esse exemplo vai ser utilizado a maneira onde se obtém o entity manager através de configuração no **web.xml**, outras implementações podem ser utilizadas também, basta que essa classe retorne o EntityManager.
Para esse exemplo é importante destacar que o arquivo **persistence.xml** deve ser visível para o módulo war (que possui o web.xml).

**Implementação do EntityManagerFactory**

```java
import com.xpert.EntityManagerFactory;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.naming.InitialContext;
import javax.naming.NamingException;
import javax.persistence.EntityManager;

public class EntityManagerFactoryImpl implements EntityManagerFactory {

    private static final Logger logger = Logger.getLogger(EntityManagerFactoryImpl.class.getName());
    private static final String ENTITY_MANAGER_REF_NAME = "java:comp/env/persistence/entityManager";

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

**Referência do entity manager no web.xml**

Essa referência é indicada seguindo o padrão do javaee. O código abaixo deve ser adicionado no **web.xml**, sendo que o _persistence-unit-name_ deve indicar o Persistence Unit que está no arquivo de configuração do JPA **persistence.xm**l.

```xml
<persistence-context-ref>
    <persistence-context-ref-name>persistence/entityManager</persistence-context-ref-name>
    <persistence-unit-name>xpertShowcasePU</persistence-unit-name>
</persistence-context-ref>
```
