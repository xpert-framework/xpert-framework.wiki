- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions#introdu%C3%A7%C3%A3o)
- [Tipos de Restrictions](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions#tipos-de-restrictions)
- [Utilizando métodos em cadeia](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions#utilizando-m%C3%A9todos-em-cadeia)
- [Utilizando a cláusula "OR"](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions#utilizando-a-cl%C3%A1usula-or)
- [Utilizando as cláusulas “MEMBER OF” e “NOT MEMBER OF”](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions#utilizando-as-cl%C3%A1usulas-member-ofe-not-member-of)
## Introdução

**Restrictions** é maneira de se adicionar restrições nas consulta, são utilizadas em muitos módulos do xpert-framework, como o `QueryBuilder`, `BaseDAO`, `LazyDataModel`.
Ao longo dessa documentação muitos exemplos utilizam as restrições, no `AbstractBaseBean` por exemplo é possível informar as restrições do `LazyDataModel`

## Tipos de Restrictions

Os tipos de restrições são definidos na enum `RestrictionType`, como mostrado abaixo:

Tipo de Restrição | Descrição
------------------|----------
RestrictionType.**EQUALS**	| igual a
RestrictionType.**NOT_EQUALS** | diferente de
RestrictionType.**GREATER_THAN** | maior que
RestrictionType.**LESS_THAN** | menor que
RestrictionType.**GREATER_EQUALS_THAN** | maior ou igual que
RestrictionType.**LESS_EQUALS_THAN** | menor ou igual que
RestrictionType.**LIKE** | que iniciam, terminam ou contenha
RestrictionType.**NOT_LIKE** | que não iniciam, não termine e não contenha
RestrictionType.**IN** | que estejam contidos em
RestrictionType.**NOT_IN** | que não estejam contidos em
RestrictionType.**NULL** | que seja null
RestrictionType.**NOT_NULL** | que não sejam null
RestrictionType.**DATE_TABLE_FILTER** | Tipo especial utilizado no LazyDataModelImpl
RestrictionType.**OR** | Cláusula “or”
RestrictionType.**START_GROUP** | Início de um agrupamento (abertura de parênteses), útil ao ser combinado com o “or”
RestrictionType.**END_GROUP** | Fim de um agrupamento (fechamento de parênteses), útil ao ser combinado com o “or”
RestrictionType.**QUERY_STRING** | Alguma String personalizada que será adicionada na consulta
RestrictionType.**MEMBER_OF** | Que pertença a uma lista. Usado para relacionamentos. Ele adiciona a cláusula `MEMBER OF` no HQL.
RestrictionType.**NOT_MEMBER_OF** | Que não pertença a uma lista. Usado para relacionamentos. Ele adiciona a cláusula `NOT MEMBER OF` no HQL.
RestrictionType.**EMPTY** | Que esteja vazio (para listas)
RestrictionType.**NOT_EMPTY** | Que não esteja vazio (para listas)



Para restrições do tipo **LIKE** ou **NOT_LIKE**, é possível definir, se é like no início, no fim ou ambos (padrão). Os possíveis tipos são:

Tipo de Restrição LIKE | Descrição
------------------|----------
LikeType.BEGIN	| que inicie com
LikeType.END | que termine com
LikeType.BOTH | que contenha (padrão quando nenhum é definido)

**Exemplos**

Recuperar pessoas com o nome Maria, ordenados por id:
```java
Restrictions restrictions = new Restrictions();
restrictions.add("nome", "Maria");
pessoas = pessoaDAO.list(restrictions, "id");
```
Pode ser usado ainda em cadeia:
```java
Restrictions restrictions = new Restrictions();
restrictions.add("nome", "Maria").add("cargo", "Auxiliar");
pessoas = pessoaDAO.list(restrictions);
```
Recuperar pessoas que possuem a String “Silva” no nome:
```java
Restrictions restrictions = new Restrictions();
restrictions.add("nome", RestrictionType.LIKE , "Silva");
pessoas = pessoaDAO.list(restrictions, "nome");
```
Recuperar pessoas que possuem carga horaria entre 6h e 8h:
```java
Restrictions restrictions = new Restrictions();
restrictions.add("cargaHoraria", RestrictionType.GREATER_EQUALS_THAN , 6);
restrictions.add("cargaHoraria", RestrictionType.LESS_EQUALS_THAN , 8);
pessoas = pessoaDAO.list(restrictions);
```
O mesmo exemplo utilizando os respectivos métodos:
```java
Restrictions restrictions = new Restrictions();
restrictions.greaterEqualsThan("cargaHoraria", 6);
restrictions.lessEqualsThan("cargaHoraria", 8);
pessoas = pessoaDAO.list(restrictions);
```
Existem muitas combinações possíveis quando se trabalha com Restrictions.

## Utilizando métodos em cadeia

Com a classe **Restrictions** é possível encadear os métodos de maneira que o código fique legível, os possíveis métodos dos restrictions são:

Método	| Equivalente a
------------------|----------
equals(String property, Object value) |	RestrictionType.**EQUALS**
notEquals(String property, Object value) | RestrictionType.**NOT_EQUALS**
greaterThan(String property, Object value) | RestrictionType.**GREATER_THAN**
lessThan(String property, Object value)	| RestrictionType.**LESS_THAN**
greaterEqualsThan(String property, Object value)  | RestrictionType.**GREATER_EQUALS_THAN**
lessEqualsThan(String property, Object value) | RestrictionType.**LESS_EQUALS_THAN**
like(String property, Object value) | RestrictionType.**LIKE**
notLike(String property, Object value) | RestrictionType.**NOT_LIKE**
in(String property, Object value) | RestrictionType.**IN**
notIn(String property, Object value) | RestrictionType.**NOT_IN**
isNull(String property)	| RestrictionType.**NULL**
isNotNull(String property) | RestrictionType.**NOT_NULL**
or() | RestrictionType.**OR**
startGroup() | RestrictionType.**START_GROUP**
endGroup() | RestrictionType.**END_GROUP**
addQueryString(String property)	| RestrictionType.**QUERY_STRING**
memberOf(Object object, String property)	| RestrictionType.**MEMBER_OF**
notMemberOf(Object object, String property)	| RestrictionType.**NOT_MEMBER_OF**
isEmpty(String property) | RestrictionType.**EMPTY**
isNotEmpty(String property) | RestrictionType.**NOT_EMPTY**

**Exemplo de Utilização**

Todos de nome "MARIA" e status "true"
 
```java
Restrictions restrictions = new Restrictions();
restrictions.equals("nome", "MARIA")
                  .equals("status", true);
```
Todos que nome cotenha "MARIA" e status "true"
```java
Restrictions restrictions = new Restrictions();
restrictions.like("nome", "MARIA")
                 .equals("status", true);
```

## Utilizando a cláusula “OR”

Para se utilizar a cláusula "or" podemos combiná-la com o `startGroup()` e o `endGroup()` esses métodos indicam respectivamente o início de um grupo e o fim.

**Exemplos**

Para montar o seguinte JPQL:
```sql
FROM person WHERE  nome = 'MARIA' OR nome = 'JOSE' OR status = true
```
Ficaria assim:
```java
Restrictions restrictions = new Restrictions();
restrictions.equals("nome", "MARIA")
                  .or()
                  .equals("nome", "JOSE")
                  .or()
                  .equals("status", true);
```

**Utilizando agrupamento de cláusulas**

Para se fazer agrupamentos de cláusulas, podemos utilizar os métodos startGroup() e endGroup() para delimitar os grupos. Considere o seguinte select:
```sql
FROM person WHERE  (nome = 'MARIA' AND status = true) OR (code = '123')
```
Ficaria assim:
```java
Restrictions restrictions = new Restrictions();
restrictions.startGroup()
                  .equals("nome", "MARIA").equals("status", true)
                  .endGroup()
                  .or()
                  .equals("code", "123");
```
A utilização dos métodos `startGroup()` e `endGroup()` torna legível consultas complexas, como essa mostrada abaixo:

```sql
FROM person 
WHERE (nome = 'MARIA' OR nome = 'JOSE') 
              AND (code = '123' OR code = '321') 
	 AND status IS NOT NULL
```

Ficaria assim:

```java
Restrictions restrictions = new Restrictions();
restrictions.startGroup()
                       .equals("nome", "MARIA").or().equals("nome", "JOSE")
                  .endGroup()
                  .startGroup()
                      .equals("code", "123").or().equals("code", "321")
                  .endGroup()
                  .isNotNull("status");
```

## Utilizando as cláusulas “MEMBER OF” e “NOT MEMBER OF” 

Essa cláusula é útil para lidar com listas e verificar se um determinado objeto está contido ou não em uma determinada lista.

Considerando o exemplo que `Pessoa` tem uma lista de `Perfis`:

```java
public class Pessoa{
   
   @ManyToMany
   private List<Perfil> perfis;

}
```

Pode-se utilizar:

```java
Restrictions restrictions = new Restrictions();
restrictions.memberOf(perfil, "perfis");
```

Recomenda-se utilizar essa cláusula com alias:

```java
QueryBuilder queryBuilder = dao.getQueryBuilder().from(Pessoa.class, "p")
Restrictions restrictions = new Restrictions();
restrictions.memberOf(perfil, "p.perfis");
queryBuilder.add(restrictions);
```




