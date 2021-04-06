- [Introdução](#introdu%C3%A7%C3%A3o)
- [Criando um QueryBuilder](#criando-um-querybuilder)
- [Selecionando todos os registros](#selecionando-todos-os-registros)
- [Ordenação do Resultado](#ordena%C3%A7%C3%A3o-do-resultado)
- [Selecionando um resultado único](#selecionando-um-resultado-%C3%BAnico)
- [Utilização de Restrictions](#utiliza%C3%A7%C3%A3o-de-restrictions)
- [Definindo o Alias](#definindo-o-alias)
- [Joins](#joins)
- [Select Distinct](#select-distinct)
- [Definindo a quantidade máxima de resultados](#definindo-a-quantidade-m%C3%A1xima-de-resultados)
- [Consulta paginada](#consulta-paginada)
- [Debug da Query](#debug-da-query)
- [Definindo os atributos na query](#definindo-os-atributos-na-query)
- [Realizando o "count" dos registros](#realizando-o-count-dos-registros)
- [Somatório com o "sum"](#somat%C3%B3rio-com-o-sum)
- [Cláusula Max](#cl%C3%A1usula-max)
- [Cláusula Min](#cl%C3%A1usula-min)
- [Cláusula AVG](#cl%C3%A1usula-avg)
- [Cláusula GROUP BY, HAVING e Agregações](#cl%C3%A1usula-group-by-having-e-agrega%C3%A7%C3%B5es)
- [Query Nativa](#query-nativa)
- [Auditoria de Query](#auditoria-de-query)


## Introdução

A classe **QueryBuilder** é um utilitário para facilitar a criação de query dinâmica, ela facilita desde comandos mais simples, como um "count", ou "sum", como consultas mais complexas, que utilizem "restrições" e cláusulas "or".

## Criando um QueryBuilder

É possível criar um **QueryBuilder** a partir de um **EntityManager**, como mostrado abaixo:

```java
QueryBuilder queryBuilder = new QueryBuilder(entityManager);
```
Além disso, os `DAOs` que implementam o `BaseDAO` possuem o método `getQueryBuilder()` esse método retorna uma nova instância do QueryBuilder:
```java
QueryBuilder queryBuilder = baseDAO.getQueryBuilder();
```

## Selecionando todos os registros

O método "from" define a classe que vai ser realizada a consulta. O método `getResultList()` realiza a consulta dos resgistros:

```java
List<Person> people = queryBuilder.from(Person.class).getResultList();
```

## Ordenação do Resultado

O método `orderBy` define a ordenação do resultado:

```java
List<Person> people = queryBuilder.from(Person.class).orderBy("name").getResultList();
```

Múltiplas ordenações pode ser definidas (pode ser definido o ASC ou DESC):

```java
List<Person> people = queryBuilder.from(Person.class).orderBy("name, code DESC").getResultList();
```
## Selecionando um resultado único

O método `getSingleResult()` chama o `getSingleResult()` da interface `Query` do JPA, mas ele não lança um `NoResultException` quando não for encontrado resultado.

```java
Person person = queryBuilder.from(Person.class).getSingleResult();
```

## Utilização de Restrictions

Os mesmos métodos utlizados nas restrictions como o "like", "equals", "greaterThan" podem ser utilizados no QueryBuilder, como mostrado abaixo:

```java
List<Person> people = queryBuilder.from(Person.class)
                                  .like("name", "Maria")
                                  .orderBy("name").getResultList();
```

O exemplo acima equivale ao JPQL:

```sql
FROM Person.class WHERE name LIKE '%Maria%' ORDER BY name
```

Outro exemplo, recuperando a pessoa de “code” 20 (retorna apenas um resultado):

```java
Person> person = queryBuilder.from(Person.class)
                             .equals ("code", 20)
                             .getSingleResult();
```

O exemplo acima equivale ao JPQL:

```sql
FROM Person.class WHERE code = 20
```

## Definindo o Alias

O "alias" da query pode ser definido no método "from":

```java
List<Person> people = queryBuilder.select("p").from(Person.class, "p");
```

O exemplo acima equivale ao JPQL:

```sql
SELECT p FROM Person.class p
```

Ao utilizar as restrições pode-se utilizar o alias definido:

```java
List<Person> people = queryBuilder.select("p")
                                   .from(Person.class, "p")
                                   .equals("p.name", "Peter")
                                   .orderBy("p.name")
                                   .getResultList();
```

O exemplo acima equivale ao JPQL:

```sql
SELECT p FROM Person.class p WHERE p.name = 'Peter' ORDER BY p.name
```

## Joins

Os métodos `innerJoin()`, `innerJoinFetch()`, `rightJoin()`, `rightJoinFetch()`, `leftJoin()` e `leftJoinFetch()` podem ser utilzados para definir os joins da consulta.

```java
List<Person> people = queryBuilder.select("p")
                                   .from(Person.class, "p")
                                   .innerJoin("p.group", "g")
                                   .orderBy("g.description")
                                   .getResultList();
```

O exemplo acima equivale ao JPQL:

```sql
SELECT p FROM Person.class p 
	     INNER JOIN p.group g
	     ORDER BY g.description
```

## Select Distinct

Para usar a cláusula "**DISTINCT**" deve-se utilizar o método `selectDistinct`. Uma das grandes utilidades dele, é evitar duplicidade na lista quando se usa o “join fetch”, como mostrado abaixo:

```java
List<Person> people = queryBuilder.selectDistinct("p")
				      .from(Person.class, "p")
				      .leftJoinFetch("p.permissions", "pe")
				      .getResultList();
```

## Definindo a quantidade máxima de resultados

Para definir o máximo de resultados na consulta deve-se utilizar o método “setMaxResults”, abaixo a consulta retornará no máximo 10 resultados:
```java
List<Person> people = queryBuilder.from(Person.class)
				      .orderBy("name")
				      .setMaxResults(10)
				      .getResultList();
```

## Consulta paginada

Assim como no Entity Manager é possível definir o `firstResult `da consulta, através do método `setFirstResult`, combinado com o `setMaxResults`, possibilitando assim a construção de consultas paginadas. O exemplo abaixo mostra uma consulta para os resultado de 0 a 10:

```java
List<Person> people = queryBuilder.from(Person.class)
                                    .orderBy("name")
                                    .setFirstResult(0)
                                    .setMaxResults(10)
                                    .getResultList();
```

## Debug da Query

Para visualizar os detalhes da query, como a string gerada e os parâmetros, pode se chamar o método `debug()`:
```java
List<Person> people = queryBuilder.from(Person.class)
                                  .orderBy("name")
                                  .debug()
                                  .getResultList();
```

## Definindo os atributos na query

Para definir quais os atributos serão selecionados na query, pode-se utilizar o método "select", no exemplo abaixo apenas os atributos "name,code,id" da classe "Person" serão selecionados, note que é necessário passar a class no método `getResultList()`:

```java
List<Person> people = queryBuilder.select("name,code,id")
                                  .from(Person.class)
                                  .orderBy("name")
                                  .getResultList(Person.class);
```

No exemplo acima, apesar de a classe Person.class possuir vários atributos, na consulta apenas serão retornados os atributos informados.

## Realizando o "count" dos registros

O método count retorna o total de registros (Long), como mostrado abaixo:

```java
Long count = queryBuilder.from(Person.class).count();
```

O exemplo acima equivale ao JPQL:

```sql
SELECT COUNT(*) FROM Person.class
```

## Somatório com o "sum"

Para realizar o somatório pode-se utilizar o método “sum()”, é necessário o cast para o tipo esperado:

```java
BigDecimal sumSalary = (BigDecimal) queryBuilder.from(Person.class).sum("salary");
```

O exemplo acima equivale ao JPQL:

```sql
SELECT SUM(salary) FROM Person.class
```

Pode ser definido o valor padrão quando o sum retornar "null", nesse exemplo caso seja null o valor retornado será `BigDecimal.ZERO`:
```java
BigDecimal sumSalary = (BigDecimal) queryBuilder.from(Person.class).sum("salary", BigDecimal.ZERO);
```

## Cláusula Max

Para realizar a consulta utilizando o MAX deve-se utilizar o método max():

```java
BigDecimal maxSalary = (BigDecimal) queryBuilder.from(Person.class).max("salary");
```

O exemplo acima equivale ao JPQL:
```sql
SELECT MAX(salary) FROM Person.class
```

## Cláusula Min

Para realizar a consulta utilizando o MIN deve-se utilizar o método min():
```java
BigDecimal minSalary = (BigDecimal) queryBuilder.from(Person.class).min("salary");
```
O exemplo acima equivale ao JPQL:
```sql
SELECT MIN(salary) FROM Person.class
```

## Cláusula AVG

Para realizar a consulta utilizando o AVG (média) deve-se utilizar o método avg():
```java
BigDecimal minSalary = (BigDecimal) queryBuilder.from(Person.class).avg("salary");
```
O exemplo acima equivale ao JPQL:
```sql
SELECT AVG(salary) FROM Person.class
```
 
## Cláusula GROUP BY, HAVING e Agregações

A cláusula `GROUP BY` é possível com o método `groupBy(string...)`, exemplo:

```java
queryBuilder
  .select("tipo", "count(*)")
  .from(Pessoa.class)
  .groupBy("tipo")
  .orderBy("tipo");
```

Para facilitar ainda mais o uso do `group by` existe o método `by`, ao utlizar ele é setar o `select`, `group by`, `order by`, como pode ser visto abaixo, onde a consulta anterior pode ser resumida:    

```java
queryBuilder
  .by("tipo")
  .aggregate(count("*"))
  .from(Pessoa.class);
```

Essa chamada acima gera o seguinte SQL:

```sql
SELECT 
  tipo, 
  count(*) 
from Pessoa 
GROUP BY 
   tipo 
ORDER BY 
   tipo
```


Para fazer agregações deve-se utilizar o método `aggregate`:

```java
//imports
import static com.xpert.persistence.query.Sql.*;


//exemplo
List<Object[]> resultado = queryBuilder
     .by("p.tipo")
     .aggregate(count("*"), sum("total"))
     .from(Pessoa.class, "p");
```

Nesse exemplo foi utilizado a importação estática `import static com.xpert.persistence.query.Sql.*;` essa classe tem alguns métodos que facilitam o de cláusulas SQL.

Como o tipo do retorno do GROUP BY não é definido, seguindo o padrão do JPA para query nativa, será um `List<Object[]>`.

**SUM**

```java
aggregate(sum("total"))
```

**MAX** 

```java
aggregate(max("id"))
```

**MIN** 

```java
aggregate(min("id"))
```

**AVG** 

```java
aggregate(avg("total"))
```

**Clásula HAVING** 

Para criar a cláusula `having`, pode se utilizar o método `having(restriction)`, ele pode ser combinado com a API de `Restrictions`, exemplo:


```java
//selecionar por tipo apena que tenham o count acima de 20
List<Object[]> resultado = 
        queryBuilder.by("tipo")
        .aggregate(count("*"))
        .from(Pessoa.class)
        .having(Restriction.greaterThan(count("*"), 20));
```

Exemplo combinando `sum`, `count`, `avg` e `having`   :

```java
List<Object[]> resultado = 
         queryBuilder.by("tipo", "data")
        .aggregate(sum("total"), avg("total"), count("*"))
        .from(Pessoa.class)
        .having(Restriction.greaterThan(count("*"), 0));
```





## Query Nativa

É possível realizar `nativeQuery` com o QueryBuider, utilizando o método `nativeQuery(true)`.

Exemplo:

```java
 List<Object[]> resultado = queryBuilder.nativeQuery(true)
                .select("id", "nome")
                .from(Pessoa.class)
                .orderBy("nome")
                .getResultList();
```

O padrão do JPA a query nativa retorna por padrão um `List<Object[]>`

**Restrictions**

Um das maiores vantagens de se usar a query nativa combinada com o `QueryBuilder` e poder fazer a combinação com a API de `Restrictions`:

```java
 List<Object[]> resultado = queryBuilder.nativeQuery(true)
                .select("id", "nome")
                .from(Pessoa.class)
                .add("ativo", true)
                .like("nome", nome)
                .orderBy("nome")
                .getResultList();
```

**Join com Query Nativa**

Para fazer o join é necessário indicar o critério de JOIN como mostrado abaixo `p.perfil_id = pe.id`:
```java
 List<Object[]> resultado = queryBuilder.nativeQuery(true)
                .select("p.id", "p.nome", "pe.descricao")
                .from(Pessoa.class, "p")
                .innerJoin("perfil", "pe", "p.perfil_id = pe.id")
                .orderBy("p.nome")
                .getResultList();
```

Isso difere um pouco do JPQL onde o o join seria apenas `innerJoin("p.perfil", "pe")`, por conta do mapeamento do JPA.

## Auditoria de Query

Com a [Auditoria de Query](https://github.com/xpert-framework/xpert-framework/wiki/Auditoria-de-Consultas) o QueryBuilder é poossível indicar que a consulta vai ser auditada através do método `audit(true)`:

```java
 dao.getQueryBuilder()
                .from(Pessoa.class)
                .audit(true);  
```



