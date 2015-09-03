- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#introdu%C3%A7%C3%A3o)
- [Arquétipos disponíveis do xpert-framework](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#arqu%C3%A9tipos-dispon%C3%ADveis-do-xpert-framework)
- [Características de um projeto gerado pelo arquétipo](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#caracter%C3%ADsticas-de-um-projeto-gerado-pelo-arqu%C3%A9tipo)
- [Configuração de banco de dados](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#configura%C3%A7%C3%A3o-de-banco-de-dados)
 - [Mapemanto das entidades](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#mapemanto-das-entidades)
 - [Tipo texto no banco de dados](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#tipo-texto-no-banco-de-dados)
 - [Geração do Data Source no glassfish](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#gera%C3%A7%C3%A3o-do-data-source-no-glassfish)
- [Criando um projeto a partir do arquétipo maven](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#criando-um-projeto-a-partir-do-arqu%C3%A9tipo-maven)
 - [Como criar um projeto a partir do arquétipo](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#como-criar-um-projeto-a-partir-do-arqu%C3%A9tipo)
 - [Executando a aplicação](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#executando-a-aplica%C3%A7%C3%A3o)
- [Estrutura de um projeto gerado a partir do arquétipo maven](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#estrutura-de-um-projeto-gerado-a-partir-do-arqu%C3%A9tipo-maven)
 - [Main](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#main)
 - [EJB](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#ejb)
 - [WAR](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#war)

## Introdução

A idéia do **arquétipo** (_archetype_) é facilitar a criação de novos projetos que utilizem o **xpert-framework**.  Através deles é possível gerar sem muito trabalho um novo projeto que já possua controle de acesso, auditoria de dados um layout base utilizando o framework **bootstrap**.

## Arquétipos disponíveis do xpert-framework

Existem 2 (dois) arquétipos: o **EAR** (**xpert-framework-ear-archetype**), e o **WAR** (**xpert-framework-war-archetype**). O EAR é dividido nos módulos "main" (classes de infraestrutura e de domínio), "ejb" (DAOs e regra de negócio) e "web" (Managed Beans e artefatos web como CSS, javascript e XHTML).

Todos os arquétipos podem ser baixados na seção de downloads no link: 

https://github.com/xpert-framework/xpert-framework/wiki#downloads

Qual módulo usar? Isso fica a cargo do desenvolvedor escolher qual deles usar, abaixo segue algumas características de cada tipo:

Archetype | Características
----------|---------------
**ear-archetype** | <ul><li>Possibilidade de compartilhar os módulos com outros projetos</li><li>Facilidade para criar novos módulos independentes </li><li>Pode levar mais tempo para ser empacotado já que múltiplos módulos estão envolvidos</li></ul>
**war-archetype** |<ul><li>Menos artefatos são gerados</li><li>Projeto único (apenas um war) </li><li>Geralmente mais simples para as IDE executar/compilar, já que precisa compilar apenas o WAR</li></ul>

## Características de um projeto gerado pelo arquétipo

Por padrão os projetos gerados pelos arquétipo do xpert-framework já possuem as seguintes tecnologias:

* Primefaces 5.2
* Hibernate 4
* bootstrap (framework CSS, HTML e javascript)
* omnifaces 1.10

O projeto já implementa o controle de acesso do xpert-framework através das classes como a `Usuario.java`, `Permissao.java`, `Perfil.java`, entre outras. Além disso, também implementa a **auditoria** do xpert-framework e registro no banco de dados dos erros gerados na aplicação.

O projeto utiliza um layout simples utilizando o framework **bootstrap**, deixando assim, as páginas responsivas.
Abaixo é descrito de forma resumida as caracteríscas do arquétipo:

**Controle de Acesso**	

* Controle de acesso através de login e senha
* Cadastro de usuários, permissões e perfis
* Controle de senhas com possibilidade de recuperação de senha por email
* Registro de acessos do usuário

**Auditoria de dados**	

* Implementação da auditoria do xpert-framework
* Registro dos inserts, updates e deletes

**Bootstrap**

* Layout gerado a partir da estrutura do framework bootstrap

**Controle de Erro**	

* Registro dos erros gerados pela aplicação
* A pilha de erros é persistida em banco de dados
* Funcionalidade no sistema para visualização da pilha de erros

## Configuração de banco de dados

### Mapemanto das entidades

O arquétipo padrão é voltado para o banco **PostgreSQL**, assim alguns detalhes devem ser mencionados quanto ao mapeamento das classes.

Por padrão as entidades que irão gerar tabelas no banco de dados usam  **sequence** para geração do seu id (conforme a especificação para mapeamento de entidade JPA), isso significa que o projeto gerado no arquétipo quando usado em bancos que não aceitam sequences deverão mudar o mapeamento do seus identificadores.
Então a classe `Usuario.java` por exemplo:

```java
@Entity
public class Usuario implements Serializable, User {

    @Id
    @SequenceGenerator(name = "Usuario", allocationSize = 1, sequenceName = "usuario_id_seq")
    @GeneratedValue(generator = "Usuario")
    private Long id;

}
```

Deve utilizar outra maneira para geração de id, por exemplo, o tipo `IDENTITY`:

```java
@Entity
public class Usuario implements Serializable, User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
	
}
```

Outros tipos para geração de identificador devem ser considerados também, como o `GenerationType.AUTO` o `GenerationType.TABLE`.

### Tipo texto no banco de dados

Classes como a `ErroSistema.java` (que mapeia os erros do sistema) utilizam tipos de text com tamanho sem definição (geralmente o varchar é gerado como 255 pelo hibernate) esse tipo é explicitado na anotação `@Column`, como mostrado abaixo:

```java
@Entity
public class ErroSistema implements Serializable {

    @Column(columnDefinition = "text")
    private String pilhaErro;
	
}
```

Esse tipo foi colocado no arquivos de constantes, então para muda-lo, basta mudar no arquivo `Constantes.java` pacote `${seupacote}.constante` (no EAR fica no módulo main). 

Assim na classe `ErroSistema.java`, por exemplo, é usado a constante:

```java
@Column(columnDefinition = Constantes.TIPO_TEXTO_BANCO)
private String pilhaErro;
```

Abaixo alguns exemplos de tipos em diferentes bancos:

```java
//oracle
public static final String TIPO_TEXTO_BANCO = "clob";

//mysql
public static final String TIPO_TEXTO_BANCO = "longtext";

//postgres
public static final String TIPO_TEXTO_BANCO = "text";
```

### Geração do Data Source no glassfish

O arquétipo padrão possui uma configuração para facilitar a geração do Data Source (com pool de conexões) no glassfish, essa configuração é descrita no arquivo glassfish-resources.xml (pasta “setup” do módulo web), como mostrado na imagem abaixo:

[[images/archetype-glassfish-resource.png]]
 
Nesse arquivo é possível configurar o driver de conexão, nome do banco de dados, usuário, senha, url. Como por padrão é gerado o arquivo voltado para o PostgreSQL, caso seja usado outro SGBD é necessário realizar as configurações nesserárias.

Observação: aparentemente existe algum comportamento no glassfish 4, que ele não reconhece esse arquivo glassfish resources, sendo assim talvez seja necessário criar o pool de conexões manualmente, pela própria interface admin dele por exemplo.

## Criando um projeto a partir do arquétipo maven

### Como criar um projeto a partir do arquétipo

Para a criação de um projeto, o **xpert-framework** disponibiliza um arquétipo do maven para facilitar o passos iniciais do projeto. O passo a passo abaixo utiliza a IDE _Netbeans_, mas pode ser usada como base para outras IDEs.

**1.** Caso já possua o archetype instalado na sua máquina pule para o passo **4**, senão, baixe o projeto **xpert-framework-ear-archetype.zip** ou o **xpert-framework-war-archetype.zip** no link:

https://github.com/xpert-framework/xpert-framework/wiki#downloads

**2.** Descompacte o archetype e abra a projeto com o Netbeans: 

**Arquivo** -> **Abrir Projeto** -> **xpert-framework-ear-archetype** (ou o **xpert-framework-war-archetype**).

**3.**	Clique com direito e selecione "Limpar e Construir", isso faz com que o Netbeans instale o arquétipo na sua máquina.

**4.**	Para criar o projeto, acesse **Arquivo** -> **Novo Projeto**. Ao abrir o tipo de projeto selecione Maven -> Projeto do Arquétipo clique em "Próximo" 

[[images/archetype-criar-1.png]]
 
**5.** Pesquise por **xpert-framework-ear-archetype** (ou o **xpert-framework-war-archetype**) e selecione o archetype encontrato, como na figura abaixo (caso não seja encontrado, a instalação não foi feita com sucesso):
 
[[images/archetype-criar-2.png]]

**6.** Clique em "Próximo", no passo seguinte será necessário informar os dados do seu projeto

**7.** Configure o projeto inserindo as informações como mostrado abaixo, e logo em seguida clique em "Finalizar". 

[[images/archetype-criar-3.png]]
 
**8.** O projeto gerado possui a seguinte estrutura:

[[images/archetype-criar-4.png]]
 
**9.** Faça o build do seu projeto (no Netbeans o “limpar e construir”)

**10.**	Caso aconteça erro ao limpar e construir, verifique se faltou alguma dependência

**11.**	Caso seja a dependência do xpert-framework, faça download no link:

https://github.com/xpert-framework/xpert-framework/wiki#downloads

**12.**	Para instalar manualmente o artefato, expanda o módulo "main" -> dependências (no caso do arquétipo war, basta expandir suas dependências):

[[images/archetype-criar-5.png]] 

**13.**	Clique com o direito em cima da dependência **xpert-framework**, e clique em "Instalar artefato manualmente":
 
[[images/archetype-criar-6.png]] 

**14.**	Caso outra dependência não seja encontrada, repita o processo para a mesma.

**15.** Caso utilize algum servidor **Java EE 7** (como o wildfly 8 ou superior ou o glassfish 4) é necessário alterar no `pom.xml` o **hibernate** para uma versão compatível, para isso abra o `pom.xml` (no arquétipo EAR ele deve está dentro do módulo **main**) e altere como mostrado abaixo :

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

Isso conclui a criação de um novo EAR a partir do arquétipo maven.

Observações importantes:

- Caso aconteça algum problema ao executar o projeto gerado, verfique a seção [Possíves problemas ao utilizar o xpert framework](https://github.com/xpert-framework/xpert-framework/wiki/Poss%C3%ADves-problemas-ao-utilizar-o-xpert-framework)
- O tutorial mostrado pode ser utilizado tanto para o **war** ou **ear**
- O arquétipo pode possuir referência a uma versão antiga de alguma lib, como por exemplo, do próprio **xpert-framework**, para resolver o problema a abra o arquivo `pom.xml` do projeto main e muda para a versão desejada.

### Executando a aplicação

Antes de executar a aplicação faça algumas verificações para evitar problemas futuros.

**1.** Vai usar um banco diferente de PostgreSQL? Ele suporta sequence? Verifique a seção [Configuração de banco de dados](https://github.com/xpert-framework/xpert-framework/wiki/Arqu%C3%A9tipo-para-cria%C3%A7%C3%A3o-de-projeto#configura%C3%A7%C3%A3o-de-banco-de-dados)

**2.** Certifique-se de ter o driver JDBC do seu banco no diretório do servidor que você vai utilizar. No glassfish por exemplo, fica no diretório `{SEU_DIRETORIO_GLASSFISH}/glassfish/lib`. 
Segue alguns links para facilitar a encontrar o driver:

Banco de Dados | Download
---------------|---------
**PostgreSQL** | http://jdbc.postgresql.org/
**MySQL** | http://www.mysql.com/products/connector/
**Oracle** | http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html
**SQL server** | http://msdn.microsoft.com/pt-br/sqlserver/aa937724.aspx

**3.** Verifique se está criado o banco de dados no seu SGBD, conforme especificado na sua configuração do Data Source. Caso esteja usando  a combinação PostgreSQL e Glassfish, o nome do banco está no **glassfish-resources.xml**,  como mostrado na seção Geração do Data Source no glassfish, por padrão o nome do banco será o nome do projeto.

**4.**	Caso esteja usando o arquétipo EAR, execute o módulo seuprojeto-ear.

**5.**	O usuário padrão da aplicação é: 

* **Usuário:** ADMIN 
* **Senha:** 1

**6.**	Caso você deseje mudar os dados que serão gerados por padrão na aplicação deve-se alterar na classe `GeracaoDadosSistema.java`

**7.**	Para possíveis problemas do projeto gerado acesse a seção de possíveis problemas

## Estrutura de um projeto gerado a partir do arquétipo maven

O projeto EAR gerado se divide em 4 módulos:

Módulo | Descrição
-------|----------
EAR | Concentra os módulos **main**, **ejb** e **war**
main | configurações comuns a todos os módulos, como o `persistence.xml`, `validation.xml`, arquivos de i18n e as classes modelo
EJB | Regras de negócio (BOs) e DAOs
WAR | xhtml, CSS, javascripts e ManagedBeans

### Main

[[images/archetype-main.png]] 
   
### EJB

[[images/archetype-ejb.png]] 
  
### WAR

[[images/archetype-war.png]] 
   
 