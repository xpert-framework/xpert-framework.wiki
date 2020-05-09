- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Unicidade-dos-campos-com-UniqueField#introdu%C3%A7%C3%A3o)
- [Definindo campos únicos em um BO genérico](https://github.com/xpert-framework/xpert-framework/wiki/Unicidade-dos-campos-com-UniqueField#definindo-campos-%C3%BAnicos-em-um-bo-gen%C3%A9rico)
- [Customização de mensagem no UniqueField](https://github.com/xpert-framework/xpert-framework/wiki/Unicidade-dos-campos-com-UniqueField#customiza%C3%A7%C3%A3o-de-mensagem-no-uniquefield)
- [Validação fora de um BO Genérico](https://github.com/xpert-framework/xpert-framework/wiki/Unicidade-dos-campos-com-UniqueField#valida%C3%A7%C3%A3o-fora-de-um-bo-gen%C3%A9rico)
- [Utilizando Restrictions com o UniqueFields](https://github.com/xpert-framework/xpert-framework/wiki/Unicidade-dos-campos-com-UniqueField#utilizando-restrictions-com-o-uniquefields)

## Introdução

Para verificar a unicidade dos campos, pode-se utilizar o objeto **UniqueField**. Com ele é possível definir um campo único, ou combinações de campos.

## Mapeamento automático de uma entidade

O xpert-framework possui o seguinte método que permite o mapeamento automático das `unique constraints` a partir de uma classe:

```java
UniqueFields uniqueFields = UniqueFields.from(Pessoa.class);
```

Conforme a especificação do JPA uma entidade pode ter suas `unique constratints` definidas das seguintes formas:

1 - Utilizando `@Column(unique = true)`  :

```java
@Column(unique = true)
private String email;
```

2 - Utilizando a anotação ` @UniqueConstraint` :

```java
@Entity
@Table(
        uniqueConstraints = {
            @UniqueConstraint(columnNames = {"nome", "uf"}),
            @UniqueConstraint(columnNames = {"codigoIbge"})
        }
)
public class Municipio implements Serializable {
}
```
Ambas as formas serão consideradas ao usar o `UniqueFields.from`.

## Definindo campos únicos em um BO genérico

Ao extender a classe `AbstractBusinessObject` (`com.xpert.core.crud`) é obrigatório implementar o método `getUniqueFields()`.

**Exemplo de Utilização**

BO sem validação de campos únicos:

```java
@Override
public List<UniqueField> getUniqueFields() {
    return null;
}
```

BO com mapeamento automático de uma determinada entidade:

```java
@Override
public List<UniqueField> getUniqueFields() {
    return UniqueFields.from(Pessoa.class);
}
```

BO onde a entidade não pode ter a descrição repetida:

```java
@Override
public List<UniqueField> getUniqueFields() {
   return new UniqueFields().add("descricao");  
}
```

Pode ainda ser usado em cadeia (no exemplo o objeto não poderia possuir a mesma descrição, nem o mesmo codigo):

```java
@Override
public List<UniqueField> getUniqueFields() {
   return new UniqueFields().add("descricao").add("codigo");  
}
```

Combinando mais de um campo, nesse exemplo o nome não pode se repetir combinado com a sigla, ou seja não pode existir esse objeto com essa mesma "descricao" e "sigla".

```java
@Override
public List<UniqueField> getUniqueFields() {
   return new UniqueFields().add("descricao","sigla");  
}
```

## Customização de mensagem no UniqueField

As mensagens podem ser customizadas conforme indicao abaixo:

```java
@Override
public List<UniqueField> getUniqueFields() {
    UniqueFields uniqueFields = new UniqueFields();
    uniqueFields.add(new UniqueField("descricao").setMessage("Custom Message"));
    return uniqueFields;
}
```

O código acima também pode ser utilizado assim:

```java
@Override
public List<UniqueField> getUniqueFields() {
   return new UniqueFields().add(new UniqueField("descricao"),  "Custom Message");  
}
```

## Validação fora de um BO Genérico

Exemplo - Não pode existir pessoa com CPF duplicado:

```java
public List<UniqueField> getUniqueFields() {
    return new UniqueFields().add("cpf");  
}

public void save(Pessoa pessoa){    
    try {
        UniqueFieldsValidation.validateUniqueFields(getUniqueFields(), pessoa, pessoaDAO);
    } catch (UniqueFieldException ex) {
        FacesMessageUtils.error(ex);
    }
}
```

`UniqueFieldException` é um `BusinessException`, sendo assim, ao ser capturado ele pode ser exibido formatado como `FacesMessageUtils`, como mostrado no exemplo acima.

## Utilizando Restrictions com o UniqueFields

É possível combinar as retrictions diretamente no `UniqueField`, isso possibilita mais opções para restringir a validação.

Para isso existe um construtor tanto da classe `UniqueField`, como a `UniqueFields` (que é a lista) que recebe como parâmetro as Restrictions.

Adicionando o campo único "nome", apenas os registros ativos:

```java
UniqueFields uniqueFields = new UniqueFields(Restriction.equals("ativo", true), "nome");
```
Adicionando o campo único “nome”, apenas os registros que não possuem "data de exclusão":

```java
UniqueFields uniqueFields = new UniqueFields(Restriction.isNull("dataExclusao"), "nome");
```
 