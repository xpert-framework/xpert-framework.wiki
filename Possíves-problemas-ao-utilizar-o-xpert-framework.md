- [O glassfish não encontra o Data Source do glassfish-resources.xml](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#o-glassfish-n%C3%A3o-encontra-o-data-source-do-glassfish-resourcesxml)
- [A aplicação não executa no glassfish 4.x, apenas no 3.x](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#a-aplica%C3%A7%C3%A3o-n%C3%A3o-executa-no-glassfish-4x-apenas-no-3x)
- [Usando o SQL Server o LazyDataModeImpl não faz a paginação e lança um erro](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#usando-o-sql-server-o-lazydatamodeimpl-n%C3%A3o-faz-a-pagina%C3%A7%C3%A3o-e-lan%C3%A7a-um-erro)
- [Ao fazer login no projeto do archetype a tela aparece em branco e um erro é lançado no glassfish 4](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#ao-fazer-login-no-projeto-do-archetype-a-tela-aparece-em-branco-e-um-erro-%C3%A9-lan%C3%A7ado-no-glassfish-4)

## O glassfish não encontra o Data Source do glassfish-resources.xml

Esse problema ocorre no **glassfish 4.x**, que por algum comportamento dele o arquivo **glassfish-resources.xml**, não é reconhecido e assim o DataSource não é criado.

**Solução**

Criar manualmente o datasource do glassfish e o recurso JNDI, a interface gráfica do admin do servidor facilita essa criação (geralmente na porta padrão 4848).

## A aplicação não executa no glassfish 4.x, apenas no 3.x

Ao executar o projeto usando o glassfish 4.x, é lançado um `NullPointerException` ao tentar fazer alguma operação com o banco de dados.

**Solução**

Adicionar a seguinte propriedade no persistence.xml:
```xml
<property name="hibernate.transaction.jta.platform" value="org.hibernate.service.jta.platform.internal.SunOneJtaPlatform" />
```

Como o glassfish 4, segue a especificação Java EE 7, é interessante também atualizar as dependências do hibernate no `pom.xml` (no projeto base padrão é a 4.0.0), para que ele já fique preparado para a especificação  JPA 2.1:

**hibernate-core**

```xml
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-core</artifactId>
	<version>4.3.5.Final</version>
</dependency>
```

**hibernate-entitymanager**

```xml
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-entitymanager</artifactId>
	<version>4.3.5.Final</version>
</dependency>
```

## Usando o SQL Server o LazyDataModeImpl não faz a paginação e lança um erro

Ao tentar fazer uma paginação em um dataTable que utiliza o `LazyDataModelImpl`, ocorre a seguinte exceção:
`javax.persistence.PersistenceException: org.hibernate.exception.GenericJDBCException: ResultSet may only be accessed in a forward direction`.

**Solução**

Inserir a seguinte configuração no **persistence.xml**:

```xml
<property name="hibernate.jdbc.use_scrollable_resultset" value="false" /> 
```

## Ao fazer login no projeto do archetype a tela aparece em branco e um erro é lançado no glassfish 4

Esse erro acontece devido a expressão` #{now}` do omnifaces, que pega a data atual. Esse bug acontece apenas no glassfish 4, na versão 4.1 esse problema já foi corrigido. 

Este bug é relatado na página no glassfih:
https://java.net/jira/browse/GLASSFISH-20775

**Solução**

Atualizar o glassfish, caso não seja possível, deve-se remover a expressão `#{now}` da página `{páginas web}/template/mainTemplate.xhml`.
 