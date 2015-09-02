- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/SequenceUpdater---Atualizando-as-sequences-do-banco-de-dados#introdu%C3%A7%C3%A3o)
- [Utilização do SequenceUpdater](https://github.com/xpert-framework/xpert-framework/wiki/SequenceUpdater---Atualizando-as-sequences-do-banco-de-dados#utiliza%C3%A7%C3%A3o-do-sequenceupdater)
 - [OracleSequenceUpdater](https://github.com/xpert-framework/xpert-framework/wiki/SequenceUpdater---Atualizando-as-sequences-do-banco-de-dados#oraclesequenceupdater)
 - [PostgreSQLSequenceUpdater](https://github.com/xpert-framework/xpert-framework/wiki/SequenceUpdater---Atualizando-as-sequences-do-banco-de-dados#postgresqlsequenceupdater)
- [Adicionando o atualizador de sequence no projeto base (criado do archetype maven)](https://github.com/xpert-framework/xpert-framework/wiki/SequenceUpdater---Atualizando-as-sequences-do-banco-de-dados#adicionando-o-atualizador-de-sequence-no-projeto-base-criado-do-archetype-maven)


## Introdução

Um grande problema quando se trata de sequences, é a manutenção desses valores, muitas vezes ao se fazer backup ou restore do banco acontece por motivos diversos (desde configuração até falha humana) de as sequences não virem com seus valores atualizados, ou mesmo virem zeradas.

Como é possível acessar todas as classes mapeadas pelo hibernate, o **xpert-framework** se utlizou disso (versão **1.8.1**) para que seja possível fazer a atualização da sequence baseada na tabelas (fazendo um `max(id)` na tabela).

## Utilização do SequenceUpdater

Considerando a tabela "pessoa" (id, nome, cpf) e  a sequence "seq_pessoa", para pegar o valor atual da sequence seria: `select max(id) from pessoa`, seguindo essa idéia foi criado a classe abstrata `SequenceUpdater` e suas implementações, atualmente para oracle e postgresql: `OracleSequenceUpdater` e `PostgreSQLSequenceUpdater`. Ambas as classes precisam de um `EntityManager` para que as entidades sejam acessadas.

### OracleSequenceUpdater

Atualizador de sequence para o banco de dados oracle, é necessário adicionar o import:

```java
import com.xpert.persistence.utils.OracleSequenceUpdater;
```

**Utilização**

```java
OracleSequenceUpdater sequenceUpdater = new OracleSequenceUpdater(entityManager);
sequenceUpdater.updateSequences();
```

### PostgreSQLSequenceUpdater

Atualizador de sequence para o banco de dados posgresql, é necessário adicionar o import:

```java
import com.xpert.persistence.utils.PostgreSQLSequenceUpdater;
```

**Utilização**

```java
PostgreSQLSequenceUpdater sequenceUpdater = new PostgreSQLSequenceUpdater(entityManager);
sequenceUpdater.updateSequences();
```

## Adicionando o atualizador de sequence no projeto base (criado do archetype maven)

1 - Certifique-se no `pom.xml` a versão do xpert-framework é a **1.8.1** ou superior
2 - Na classe `GeracaoDadosSistema` criar o seguinte método (caso seja oracle usar o `OracleSequenceUpdater`):

```java
public void updateSequences(){
     SequenceUpdater sequenceUpdater = new PostgreSQLSequenceUpdater(dao.getEntityManager());
     sequenceUpdater.updateSequences();
}
```

3 - Na classe `GeracaoDadosMB` criar o seguinte método:

```java
public void updateSequences() {
   geracaoDadosSistema.updateSequences();
}
```

4 - Na página `maker.xhtml` adicionar o commandButton (ao lado do botão  “Gerar Dados”) que chamará a ação:

```xml
<p:commandButton action="#{geracaoDadosMB.updateSequences}" 
                 value="Update Sequences"
                 update="@form" process="@this"/>
```


5 - Acessar a página **maker.jsf** na aba "Geração de Dados", clicar em "Update Sequences". Lembre-se que por padrão essa página **maker.jsf**, só é acessível estando logado no sistema com um super usuário. 