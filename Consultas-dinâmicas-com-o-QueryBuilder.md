- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#introdu%C3%A7%C3%A3o)
- [Criando um QueryBuilder](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#criando-um-querybuilder)
- [Selecionando todos os registros](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#selecionando-todos-os-registros)
- [Ordenação do Resultado](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#ordena%C3%A7%C3%A3o-do-resultado)
- [Selecionando um resultado único](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#selecionando-um-resultado-%C3%BAnico)
- [Utilização de Restrictions](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#utiliza%C3%A7%C3%A3o-de-restrictions)
- [Definindo o Alias](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#definindo-o-alias)
- [Joins](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#joins)
- [Select Distinct](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#select-distinct)
- [Definindo a quantidade máxima de resultados](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#definindo-a-quantidade-m%C3%A1xima-de-resultados)
- [Consulta paginada](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#consulta-paginada)
- [Debug da Query](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#debug-da-query)
- [Definindo os atributos na query](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#definindo-os-atributos-na-query)
- [Realizando o "count" dos registros](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#realizando-o-count-dos-registros)
- [Somatório com o "sum"](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#somat%C3%B3rio-com-o-sum)
- [Cláusula Max](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#cl%C3%A1usula-max)
- [Cláusula Min](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#cl%C3%A1usula-min)
- [Cláusula AVG](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder#cl%C3%A1usula-avg)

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
 