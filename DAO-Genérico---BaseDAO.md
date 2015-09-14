- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#introdu%C3%A7%C3%A3o)
- [Métodos do BaseDAO](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#m%C3%A9todos-do-basedao)
 - [save](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#save)
 - [merge](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#merge)
 - [saveOrMerge](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#saveormerge)
 - [update (Implementação do Hibernate)](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#update-implementa%C3%A7%C3%A3o-do-hibernate)
 - [saveOrUpdate (Implementação do Hibernate)](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#saveorupdate-implementa%C3%A7%C3%A3o-do-hibernate)
 - [find](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#find)
 - [listAll](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#listall)
 - [list](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#list)
 - [unique](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#unique)
 - [count](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#count)
 - [listAttributes](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#listattributes)
 - [findAttribute](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#findattribute)
 - [findList](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#findlist)
 - [getInitialized](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#getinitialized)
 - [delete](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#delete)
 - [remove](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#remove)
 - [Query personalizada](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#query-personalizada)
- [Passando Parâmetros nos métodos do BaseDAO](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#passando-par%C3%A2metros-nos-m%C3%A9todos-do-basedao)
 - [Usando Map](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#usando-map)
 - [Restriction e Restrictions] (https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO#restriction-e-restrictions)

## Introdução
O **xpert-framework** possui um conjunto de classes para a parte de Persistência, dentre eles o DAO genérico chamado BaseDAO, sendo que sua implementação é o `BaseDAOImpl` (ambos do pacote `com.xpert.persistence.dao`).
Os principais métodos do BaseDAO são:
* find
* listAll
* list
* unique
* count
* findAttribute
* listAttributes

## Métodos do BaseDAO

### save

Salva uma entidade no banco de dados através do `entityManager.persist()`. Nesse método é possível passar um parâmetro indicando se deve ser feita ou não a auditoria.

**Exemplo de utilização**

```java
pessoaDAO.save(pessoa);
```

### merge

Salva uma entidade no banco de dados através do `entityManager.merge()` e retorna uma instância dessa entidade fornecida pelo entity manager. Nesse método é possível passar um parâmetro indicando se deve ser feita ou não a auditoria.

**Exemplo de utilização**

```java
pessoaDAO.merge(pessoa);
```

### saveOrMerge

Salva uma entidade no banco de dados através do `entityManager.persist()` caso o id da entidade esteja nulo (inserção), ou o `entityManager.merge()` caso esteja preenchido (atualização). Nesse método é possível passar um parâmetro indicando se deve ser feita ou não a auditoria.

**Exemplo de utilização**

```java
pessoaDAO.saveOrMerge(pessoa);
```

### update (Implementação do Hibernate)

Atualiza uma entidade no banco de dados através do `session.update()`. Nesse método é possível passar um parâmetro indicando se deve ser feita ou não a auditoria.

Observação: na especificação do JPA, não existe o método update, ele é específico do Hibernate e é chamado através do objeto `Session` e não do `EntityManager`.

**Exemplo de utilização**

```java
pessoaDAO.update(pessoa);
```

### saveOrUpdate (Implementação do Hibernate)

Atualiza uma entidade no banco de dados através do `session.saveOrUpdate()`. Nesse método é possível passar um parâmetro indicando se deve ser feita ou não a auditoria.

Observação: na especificação do JPA, não existe o método saveOrUpdate, ele é específico do Hibernate e é chamado através do objeto Session e não do EntityManager.

**Exemplo de utilização**

```java
pessoaDAO. saveOrUpdate(pessoa);
```

### find

Seleciona do banco uma entidade a partir do seu id.

**Exemplo de utilização**

Recuperar a Pessoa do id 100 (tipo Long):

```java
Pessoa pessoa = pessoaDAO.find(100L);
```

Pode ser utilizado passando a classe:

```java
Pessoa pessoa = dao.find(100L, Pessoa.class);
```

### listAll

Seleciona do banco todos os registros de uma entidade.

**Exemplo de utilização**

```java
List<Pessoa> pessoas = pessoaDAO.listAll();
```
Trazendo o resultado ordenado por nome:
```java
List<Pessoa> pessoas = pessoaDAO.listAll("nome");
```

### list

Retorna uma lista de registros a partir dos parâmetro informados.

**Exemplo de utilização**

Recuperar pessoas com carga horária de 8h, ordenados por id:

```java
Restrictions restrictions = new Restrictions();
restrictions.add("cargaHoraria", 8);
pessoas = pessoaDAO.list(restrictions, "id");
```

O método ainda pode ser chamado da seguinte maneira e possuirá o mesmo resultado:

```java
pessoas = pessoaDAO.list("cargaHoraria", 8, "id");
```

### unique

Semelhante ao `list()`, porém esse retorna apenas um único resultado.

**Exemplo de utilização**

Recuperar a pessoa de nome “JOHN”.

```java
Restrictions restrictions = new Restrictions();
restrictions.add("nome", "JOHN");
pessoas = pessoaDAO.unique(restrictions);
```

O método ainda pode ser chamado da seguinte maneira e possuirá o mesmo resultado:

```java
pessoas = pessoaDAO.unique("nome", "JOHN");
```

O método `unique()` deve ser usado com cuidado, pois caso existam 2 resultados, ele limitará apenas a 1.

### count

Retorna o total (`java.lang.Long`) de registros a partir dos parâmetro informados.

**Exemplo de utilização**

Recuperar total de pessoas com o nome carga horária de 8h, ordenados por id:

```java
Restrictions restrictions = new Restrictions();
restrictions.add("cargaHoraria", 8);
Long total = pessoaDAO.count(restrictions);
```

O método ainda pode ser chamado da seguinte maneira e possuirá o mesmo resultado:

```java
Long total = pessoaDAO.count("cargaHoraria", 8);
```

### listAttributes

Recupera o objeto por demanda, informando apenas os campos a serem recuperados.

**Exemplo de utilização**

Supondo que existam 10 atributos no objeto Pessoa, desses atributos é necessário apenas o nome e o id, a chamada do método ficaria assim:
```java
pessoas = pessoaDAO.listAttributes("id, nome");
```
Assim como os métodos citados anteriormente, é possível passar Map ou Restrictions, para filtrar a consulta.

### findAttribute

Recupera algum atributo de um dado registro.

**Exemplo de utilização**

Supondo que você tenha em mãos o id de uma Pessoa e quer recuperar o perfil. Para evitar recuperar o objeto pessoa e depois fazer o `getPerfil()`, por questão de desempenho pode-se utilizar dessa maneira:
```java
perfil = pessoaDAO.findAttribute("perfil", 1L);
```

Também é possível, passar o objeto no lugar do id:

```java
perfil = pessoaDAO.findAttribute("perfil", pessoa);
```

### findList

Semelhante ao `findAttribute`, porém este retorna uma lista.

**Exemplo de utilização**

```java
perfil = pessoaDAO.findList("permissoes", 1L);
```

Também é possível, passar o objeto no lugar do id:

```java
perfil = pessoaDAO.findList("permissoes", pessoa);
```
### getInitialized

Força recuperar um objeto _LAZY_ carregado. 

Supondo que Pessoa possua o atributo perfil, se em um dado momento, perfil esteja lazy, acessar esse objeto causaria um `LazyInitializationException`, para pegar esse atributo, uma das soluções seria usar o método `findAttribute()`, citado anteriormente, a outra seria usar `getInitialized()`, da seguinte maneira:

```java
perfil = pessoaDAO. getInitialized(pessoa.getPerfil());
```

### delete

Deleta a entidade a partir do id. Esse exclusão é feita a partir de HQL, montando uma Query que ficarica algo como : `DELETE FROM Entidade WHERE id = ?1`.

**Exemplo de utilização**

Deletar a pessoa de id 11

```java
pessoaDAO. delete(11L);
```

O método delete(), não considera o cascade mapeado no JPA.

### remove

Deleta a entidade a partir do objeto. Essa exclusão é feita a partir do método `remove()` do EntityManager.

**Exemplo de utilização**

Deletar uma determinada pessoa:
```java
pessoaDAO. remove(pessoa);
```
O método `remove()` faz chamada ao `entityManager.remove()` do JPA, sendo assim, ele considera o cascade.
Possui um pior desempenho, pois caso um objeto passado não esteja associado a sessão, é feito um merge, antes da remoção para inserir este objeto na sessão.

### Query personalizada

Algumas vezes é necessário fazer consultas personalizadas, onde os métodos genéricos citados não abrangem.

**Exemplo de utilização**

Consultar pessoas com nome “Maria” ou nome “Joao” e que possuam carga horaria de 6h.

```java
StringBuilder queryString = new StringBuilder();
queryString.append("FROM ").append(getEntityClass().getName()).append(" p ");
queryString.append("WHERE (p.nome = ?1 or p.nome = ?2) AND p.cargaHoraria = ?3 ");

Query query = getEntityManager().createQuery(queryString.toString());

//setando parametros
query.setParameter(1, "Maria");
query.setParameter(2, "Joao");
query.setParameter(3, 6);

List<Pessoa> pessoas = query.getResultList();
```

A principal função deste tópico foi mostrar que o `entityManager`, e entidade (`Pessoa.class`) é acessível nas classes que implementam o **BaseDAO** e algumas boas práticas para criação de Query. Na verdade o trecho acima se refere basicamente a criação de um JPQL.

## Passando Parâmetros nos métodos do BaseDAO

Nos métodos do BaseDAO (count, list, etc...) pode-se passar 2 tipos de parâmetros: `Map` e `Restrictions`. Restrictions são mais aconselháveis, pois podem determinar o tipo (like, equals, in, etc...).


### Usando Map<String, Object>

String: nome do campo, Object: valor do campo.

Recuperar pessoas com o nome Maria:

```java
Map<String, Object> parameters = new HashMap<String, Object>();
parameters.put("nome", "Maria");
List<Pessoa> pessoas = pessoaDAO.list(parameters);
```

Podem ser inseridos vários objetos no Map, e pode-se passar a ordenação. O exemplo abaixo lista as pessoas de nome Maria e de carga horária 8h ordenados por id.

```java
Map<String, Object> parameters = new HashMap<String, Object>();
parameters.put("nome", "Maria");
parameters.put("cargaHoraria", 8);

List<Pessoa> pessoas = pessoaDAO.list(parameters, "id");
```

A query gerada seria:

```sql
SELECT FROM Pessoa WHERE nome = 'Maria' and cargaHoraria = 8
```

É importante destacar que o `HashMap` não guarda a ordem de adição dos atributos, então a ordem dos campos após a cláusula _WHERE_ pode não ser preservada. Para preservar a ordem pode-se usar `LinkedHashMap`.

### Restriction e Restrictions

É possível adicionar restrições nos métodos do `BaseDAO` através das Restritions para mais detalhes da sua utilização visualizar o capítulo [Restrictions](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions)
 