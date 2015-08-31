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
