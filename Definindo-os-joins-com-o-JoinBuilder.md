- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Definindo-os-joins-com-o-JoinBuilder#introdu%C3%A7%C3%A3o)
- [Entendendo o problema dos joins](https://github.com/xpert-framework/xpert-framework/wiki/Definindo-os-joins-com-o-JoinBuilder#entendendo-o-problema-dos-joins)
- [Utilizando os joins no LazyDataModelImpl](https://github.com/xpert-framework/xpert-framework/wiki/Definindo-os-joins-com-o-JoinBuilder#utilizando-os-joins-no-lazydatamodelimpl)
- [Utilizando o JoinBuilder no AbstractBaseBean](https://github.com/xpert-framework/xpert-framework/wiki/Definindo-os-joins-com-o-JoinBuilder#utilizando-o-joinbuilder-no-abstractbasebean)
- [Indicando a cláusula distinct no JoinBuilder](https://github.com/xpert-framework/xpert-framework/wiki/Definindo-os-joins-com-o-JoinBuilder##indicando-a-cl%C3%A1usula-distinct-no-joinbuilder)

## Introdução

O **JoinBuilder** é uma classe que permite fazer a definição dos joins a serem utilizados em algumas partes do framework, como por exemplo o `LazyDataModelImpl`. Através dele podemos definir quais relacionamentos serão carregados através da utilização de "joins" e do "fetch" (seguindo a especificação do JPA para JPQL).

## Entendendo o problema dos joins

Ao se realizar um select em uma entidade que possui relacionamento, podemos enfrentar o problema do n+1 (onde para cada registro talvez seja necessário mais um select para carregar seu relacionamento).

Para descrever melhor, considere o seguinte cenário:

Classe `Pessoa.java`:

```java
@Entity
public class Pessoa{
 
     @Id
     private Long id;
     private String nome;
     @ManyToOne
     private Empresa empresa;
}
```

Classe `Empresa.java`:

```java
@Entity
public class Empresa{
 
     @Id
     private Long id;
     private String nome;
}
```

Veja que no relacionamento acima, pessoa tem uma empresa representada através do `@ManytoOne`.
Considerando o seguinte JPQL:
```sql
SELECT p FROM Pessoa p
```
Supondo que ele retornasse 5 registros distintos, e cada um com uma empresa diferente, nós teríamos gerado o seguinte sql:

```sql
select p.id, p.nome, p.empresa_id from pessoa p
```

E para carregar as empresas seria gerado algo parecido com os seguintes SQL (onde o prepared statement “?” seria o id da empresa recuperado do primeiro select):

```sql
select e.id, e.nome from empresa e where e.id = ?
select e.id, e.nome from empresa e where e.id = ?
select e.id, e.nome from empresa e where e.id = ?
select e.id, e.nome from empresa e where e.id = ?
select e.id, e.nome from empresa e where e.id = ?
```

Isso porque no exemplo são apenas 5 registros, imagine um cenário de 20, 30, 100…
Para que esse relacionamento com empresa já viesse carregado, poderíamos usar o "JOIN FETCH" no JPQL:

```sql
SELECT p FROM Pessoa p JOIN FETCH Empresa e
```

O resultado em SQL iria usar um join para já carregar o resulta da tabela empresa, resultando em algo parecido com:

```sql
select p.id, p.nome, p.empresa_id, e.id, e.nome from pessoa p inner join empresa e on p.empresa_id = e.id
```

Basicamente ao se usar o "join fetch" é indicado para o JPA que a consulta deve trazer o relacionamento já carregado.

## Utilizando os joins no LazyDataModelImpl

O `LazyDataModelImpl` do xpert-framework é uma implementação do LazyDataModel do primefaces, a idéia é trazer os registros de maneira paginada. Como o LazyDataModelImpl utiliza consultas JQPL, o mesmo problema do n+1 pode acontecer.

Para indicar os joins, é possível usar o JoinBuilder, e assim é possível definir o comportamento dos joins no construtor do LazyDataModelImpl:

```java
LazyDataModelImpl dataModel = new LazyDataModelImpl("nome", pessoaDAO, joinBuilder);
```

É possível ainda setar através do setJoinBuilder:

```java
LazyDataModelImpl dataModel = new LazyDataModelImpl("nome", pessoaDAO);
dataModel.setJoinBuilder(joinBuilder);
```

Usando o exemplo anterior das classes `Pessoa.java` e `Empresa.java` poderíamos criar o join builder da seguinte maneira:

```java
//criando o join builder onde "p" será o root alias da query
JoinBuilder joinBuilder = new JoinBuilder("p");
joinBuilder.leftJoinFetch("p.empresa", "e");
 
//criando o data model e setando o joinBuilder onde a ordenação padrão será "p.nome"
LazyDataModelImpl dataModel = new LazyDataModelImpl("p.nome", personDAO);
dataModel.setJoinBuilder(joinBuilder);
```

É importante lembrar que nesse caso foi definido o alias foi definido como "p", então se for necessário adicionar Restrictions no data model, deve-se utilizar o alias, como mostrado abaixo:

```java
//onde o nome é "like" Maria
Restrictions restrictions = new Restrictions();
restrictions.like("p.nome", "Maria");
```

É possível definir o tipo de join, para isso, podemos utilizar por exemplo os seguintes métodos:

**Sem o Fetch**

* leftJoin(String join, String alias)
* innerJoin(String join, String alias)
* rightJoin(String join, String alias)

**Com o Fetch**

* leftJoinFetch(String join, String alias)
* innerJoinFetch(String join, String alias)
* rightJoinFetch(String join, String alias)

## Utilizando o JoinBuilder no AbstractBaseBean

O `AbstractBaseBean` é um Managed Bean genérico para criação de CRUD, por padrão ele possui um LazyDataModelImpl que será utilizando na listagem dos registros.

Podemos definir o JoinBuilder sobrescrevendo o método `getDataModelJoinBuilder()`, como mostrado abaixo:

```java
@ManagedBean
@ViewScoped
public class PersonMB extends AbstractBaseBean<Person> {
 
    @EJB
    private PersonBO personBO;
 
    @Override
    public AbstractBusinessObject getBO() {
        return personBO;
    }
    @Override
    public String getDataModelOrder() {
        return "p.nome";
    }
    @Override
    public JoinBuilder getDataModelJoinBuilder() {
        return new JoinBuilder("p").innerJoinFetch("p.empresa", "e");
    }
 
}
```

## Indicando a cláusula distinct no JoinBuilder

No `JoinBuilder `é possível indicar se um `distinct` será aplicado. Para isso é só utilizar o construtor que indica o distinct, como mostrado abaixo:

```java
JoinBuilder joinBuilder = new JoinBuilder("u", true);
```

Indicar o distint pode ser útil ao se utilizar o `LazyDataModelImpl` por exemplo, pois consultas mais complexas podem ser utilizadas.

Um exemplo que pode ser usado é o cenário de `Usuario` e `Perfil`, onde um usuário tem vários perfis, para adicionar um perfil em específico, pode-se utilizar em um `AbstractBaseBean`:

```java
public JoinBuilder getDataModelJoinBuilder() {
       return new JoinBuilder("u", true).leftJoin("u.perfis", "p");
}
```

Assim pode-se adicionar restrições (nesse caso o "p" foi definido no `getDataModelJoinBuilder`):

```java
public List<Restriction> getDataModelRestrictions() {
      return new Restrictions().add("p", perfil);
}
```

É importante ressaltar que nesse exemplo acima ao trocar o `leftJoin` por `leftJoinFetch`, por limitações do **hibernate**, o `LazyDataModel` perde sua capacidade de paginação no banco de dados e a paginação passa a ser feita em memória.
