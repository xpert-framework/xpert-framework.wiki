- [Configurando o Wildfly e o Projeto](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#configurando-o-wildfly-e-o-projeto)
 - [Configurando o Driver do banco de dados](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#1---configurando-o-driver-do-banco-de-dados)
 - [Adicionando a refrência driver no standalone.xml](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#2---adicionando-a-refr%C3%AAncia-driver-no-standalonexml)
 - [Criando o datasource no standalone.xml](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#3---criando-o-datasource-no-standalonexml)
 - [Criando o banco de dados](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#4---criando-o-banco-de-dados)
 - [Alterar o persistence.xml](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#5---alterar-o-persistencexml)
 - [Alterar o pom.xml para que o hibernate fique como provided](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#6---alterar-o-pomxml-para-que-o-hibernate-fique-como-provided)
 - [ManagedBeans do módulo main não são reconhecidos](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#7---managedbeans-do-m%C3%B3dulo-main-n%C3%A3o-s%C3%A3o-reconhecidos)
 - [Fazendo deploy da aplicação](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#8---fazendo-deploy-da-aplica%C3%A7%C3%A3o)
- [Problemas que podem acontecer na aplicação](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#problemas-que-podem-acontecer-na-aplica%C3%A7%C3%A3o)
 - [Erro no upload do Primefaces](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#erro-no-upload-do-primefaces)
 - [Erro ao tentar ler o persistence.xml](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#erro-ao-tentar-ler-o-persistencexml)
 - [Omnifaces lançando erro ao entrar na página](https://github.com/xpert-framework/xpert-framework/wiki/Configurando-um-projeto-criado-do-archetype-para-executar-no-servidor-JBoss-Wildfly#omnifaces-lan%C3%A7ando-erro-ao-entrar-na-p%C3%A1gina)


## Configurando o Wildfly e o Projeto

Nesta seção será mostrado como configurar um projeto criado a partir do archetype para ser executado no servidor **Jboss Wildfly** com o banco de dados **Postgres**.

O Servidor wildfly pode ser baixado aqui http://wildfly.org/downloads/

### 1 - Configurando o Driver do banco de dados 

Adicionar o _Driver_ do Postgres (deve-se criar a pasta "org/postgresql/main"):

`{WildFly.Home}/modules/system/layers/base/org/postgresql/main/`

Nessa pasta criar o arquivo `module.xml`, com o conteúdo:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="urn:jboss:domain:datasources:2.0" name="org.postgresql">
  <resources>
    <resource-root path="postgresql-9.3-1102.jdbc41.jar"/>
  </resources>
  <dependencies>
     <module name="javax.api"/>
     <module name="javax.transaction.api"/>
   </dependencies>
</module>
```

Isso deve ser feito pois por padrão o driver do postgres não está presente no servidor.

### 2 - Adicionando a refrência driver no standalone.xml

Dentro do arquivo `standalone.xml` Na seção "drivers" adicionar:

```xml
<driver name="postgresql" module="org.postgresql">
    <xa-datasource-class>org.postgresql.xa.PGXADataSource</xa-datasource-class>
</driver>
```

### 3 - Criando o datasource no standalone.xml

Ainda no arquivo `standalone.xml` criar o datasource:

```xml
<datasource jta="true" jndi-name="java:jboss/datasources/jdbc/projetoDS" pool-name="xpert-framework-base" enabled="true" use-java-context="true">
    <connection-url>jdbc:postgresql://localhost:5432/projeto</connection-url>
    <driver>postgresql</driver>
    <transaction-isolation>TRANSACTION_READ_COMMITTED</transaction-isolation>
    <pool>
        <min-pool-size>10</min-pool-size>
        <max-pool-size>100</max-pool-size>
        <prefill>true</prefill>
    </pool>
    <security>
        <user-name>postgres</user-name>
        <password>postgres</password>
    </security>
    <statement>
        <prepared-statement-cache-size>32</prepared-statement-cache-size>
        <share-prepared-statements>true</share-prepared-statements>
    </statement>
</datasource>
```

Não esqueça de alterar o valor das tags `user-name` e `password` para sua respectiva configuração.

### 4 - Criando o banco de dados

Caso não esteja criado ainda, crie o banco que nesse exemplo recebeu o nome de "projeto" no postgres, como definido dentro de `<connection-url>`


### 5 - Alterar o persistence.xml

Dentro do projeto criado pelo archetype abra o `persistence.xml` e altere o nome do JNDI:

```xml
<jta-data-source>java:/jboss/datasources/jdbc/projetoDS</jta-data-source>
```

Caso esta a propriedade `hibernate.transaction.jta.platform` esteja definida como `org.hibernate.service.jta.platform.internal.SunOneJtaPlatform`, esta deve ser removida do `persistence.xml` pois é essa plataforma é para uso do servidor glassfish.

Observação: para projetos EAR, é necessário definir os seguintes módulos globais, pois quando um módulo EJB tenta acessar coisas da especificação faces (e outros módulos) uma exceção `ClassNotFoundException` pode ser lançada:

Dentro do `standalone.xml` na seção  `<subsystem xmlns="urn:jboss:domain:ee:2.0">` adicionar a configuração:

```xml
<global-modules>
      <module name="javax.api" slot="main"/>
      <module name="javax.faces.api" slot="main"/>
      <module name="org.dom4j" slot="main"/>
</global-modules>
```

### 6 - Alterar o pom.xml para que o hibernate fique como provided

Os módulos hibernate-core e hibernate-entitymanager devem ficar com o escopo de provided, pois o wildfly já os possui, para isso basta adicionar a tag `<scope>provided</scope>`, como mostrado abaixo:

**hibernate-core**

```xml
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-core</artifactId>
    <version>4.3.5.Final</version>
    <scope>provided</scope>
</dependency>
```

**hibernate-entitymanager**

```xml
<dependency>
    <groupId>org.hibernate</groupId>
    <artifactId>hibernate-entitymanager</artifactId>
    <version>4.3.5.Final</version>
    <scope>provided</scope>
</dependency>
```

### 7 - ManagedBeans do módulo main não são reconhecidos

Observação: Esse problema é apenas para o archetype EAR.

Os managed beans que ficam dentro do módulo main não são reconhecidos nas páginas, lançando assim um erro. Exemplo desses managed beans: `ClassMB`, `FindAllBean`, `ConstantesMB` entre outros.

**Solução**

Mudar esses managed beans do módulo "main" para o módulo "web".

Caso o managed bean seja necessário no módulo "main" outra possível solução é declará-los no `faces-config.xml`, exemplo:

```xml
<managed-bean>
	<managed-bean-class>com.sistema.ClassMB</managed-bean-class>
	<managed-bean-scope>request</managed-bean-scope>
	<managed-bean-name>classMB</managed-bean-name>
</managed-bean>
```

### 8 - Fazendo deploy da aplicação

As IDEs geralmente possuem integração com o wildfly, onde basta selecionar o servidor que se deseja executar. Caso o deploy seja de maneira manual, deve-se colocar o WAR ou EAR dentro da pasta `standalone/deployments/`, caso o servidor já esteja iniciado ele irá fazer o deploy da aplicação.

## Problemas que podem acontecer na aplicação

### Erro no upload do Primefaces

Ao tentar realizar um upload do primefaces um `NullPointerException` é lançado.

Como o Wildfly é a versão 2.2 do JSF, aparentemente o primefaces utiliza a API do servlet para isso, e não a api commons.

**Solução**

Adicionar no `web.xml` a configuração para forçar usar a commons:

```xml
<context-param>
   <param-name>primefaces.UPLOADER</param-name>
   <param-value>commons</param-value>
</context-param>
```

Mais informaçãos no stackoverflow:

http://stackoverflow.com/questions/19262356/file-upload-doesnt-work-with-ajax-in-primefaces-4-0-jsf-2-2-x-javax-servlet-s

### Erro ao tentar ler o persistence.xml

Ao tentar ler o persistence.xml esse erro acontece:

```
java.lang.ClassCastException: org.dom4j.DocumentFactory cannot be cast to org.dom4j.DocumentFactory
```

O detalhe sobre esse erro é que ele nem sempre acontece, a causa dele se deve a lib **dom4j** está duplicada no classpath, o wildfly já possui ela, e caso a aplicação possua também isso causará a duplicidade.

**Solução**

Remover a dependência da lib **dom4j** nas dependências que tiverem ela, abaixa segue algumas dependências que importam ela:

* hibernate-core
* hibernate-entitymanager
* jasperreports

Pode-se remover através do `pom.xml`, como mostrado abaixo:

```xml
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-core</artifactId>
	<version>4.3.5.Final</version>
	<scope>provided</scope>
	<exclusions>
		<exclusion>
			<groupId>dom4j</groupId>
			<artifactId>dom4j</artifactId>
		</exclusion>
	</exclusions>
</dependency>
```

### Omnifaces lançando erro ao entrar na página

Observação: Esse problema é apenas para o archetype EAR.

Ao entrar na página um erro era lançado com relação a componentes não encontrados do **omnifaces**.

**Solução**

* Atualizar o framework omnifaces para o 1.10 (ou maior)
* Inserir a dependência do omnifaces diretamente no módulo "web", assim ao gerar o EAR, ele será inserido dentro de `WEB-INF/lib`, para isso mude no "main" o escopo para `provided`:

Módulo main (alterar para provided):

```xml
<dependency>
	<groupId>org.omnifaces</groupId>
	<artifactId>omnifaces</artifactId>
	<version>1.10</version>
	<scope>provided</scope>
</dependency>
```

Módulo web (adicionar a dependência):

```xml
<dependency>
	<groupId>org.omnifaces</groupId>
	<artifactId>omnifaces</artifactId>
	<version>1.10</version>
</dependency>
```

 