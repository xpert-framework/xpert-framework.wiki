- [O glassfish não encontra o Data Source do glassfish-resources.xml](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#o-glassfish-n%C3%A3o-encontra-o-data-source-do-glassfish-resourcesxml)
- [A aplicação não executa no glassfish 4.x, apenas no 3.x](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#a-aplica%C3%A7%C3%A3o-n%C3%A3o-executa-no-glassfish-4x-apenas-no-3x)
- [Usando o SQL Server o LazyDataModeImpl não faz a paginação e lança um erro](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#usando-o-sql-server-o-lazydatamodeimpl-n%C3%A3o-faz-a-pagina%C3%A7%C3%A3o-e-lan%C3%A7a-um-erro)
- [Ao fazer login no projeto do archetype a tela aparece em branco e um erro é lançado no glassfish 4](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#ao-fazer-login-no-projeto-do-archetype-a-tela-aparece-em-branco-e-um-erro-%C3%A9-lan%C3%A7ado-no-glassfish-4)
- [Netbeans não consegue autocompletar os componentes do xpert-framework](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework#netbeans-n%C3%A3o-consegue-autocompletar-os-componentes-do-xpert-framework)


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

## Netbeans não consegue autocompletar os componentes do xpert-framework

Esse problema acontece no Netbeans quando se tenta autocompletar os componentes do framework, porém apenas os "composite components" são afetados, esse bug já existe a algum tempo, segue alguns links de usuários relatando o problema:

* http://stackoverflow.com/questions/21607320/jsf-composite-components-in-jar-not-recognised-in-netbeans
* http://stackoverflow.com/questions/17130745/composite-components-in-an-external-jar-are-not-recognized-in-netbeans
* http://stackoverflow.com/questions/16272921/jsf-composite-component-netbeans

No próprio netbeans existe o bug relatado:

* https://netbeans.org/bugzilla/show_bug.cgi?id=224395

**Solução**

Uma solução é baixar o código fonte do xpert-framework e abrí-lo no Netbeans, assim ele passa a reconhcer os componentes e autocompletar os componentes e atributos.

**Baixando o código fonte para usuários do git**

Para baixar o código fonte utilize a página do github https://github.com/xpert-framework/xpert-framework e se utiliza o git, basta usar a opção "Clone in Desktop".

**Baixando o código fonte para não usuários do git**

Para baixar o código fonte utilize a página do github https://github.com/xpert-framework/xpert-framework e caso não utilize o git use a opção "Download ZIP", após baixar, basta descompactar o arquivo.





 