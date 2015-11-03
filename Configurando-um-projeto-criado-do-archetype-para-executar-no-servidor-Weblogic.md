## Configurando o Projeto
 
Nesta seção será mostrado como configurar um projeto criado a partir do archetype para ser executado no servidor **Oracle Weblogic**.

### 1 - Criar o arquivo weblogic.xml

Criar o arquivo `weblogic.xml` dentro de WEB-INF, o conteúdo do arquivo é mostrado abaixo:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<weblogic-web-app xmlns="http://xmlns.oracle.com/weblogic/weblogic-web-app" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd http://xmlns.oracle.com/weblogic/weblogic-web-app http://xmlns.oracle.com/weblogic/weblogic-web-app/1.0/weblogic-web-app.xsd">
  <context-root>/nomedocontexto</context-root>
</weblogic-web-app>
```

### 2 - Alterar o persistence.xml

No arquivo `persistence.xml` a propriedade `hibernate.transaction.jta.platform` deve ser alterada para a implementação do weblogic, como mostrado abaixo:

```xml
<property name="hibernate.transaction.jta.platform" value="org.hibernate.service.jta.platform.internal.WeblogicJtaPlatform" />
```

