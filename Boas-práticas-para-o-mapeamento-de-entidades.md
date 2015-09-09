Aqui serão listadas algumas dicas e boas práticas para o mapeamento de entidades JPA. Uma vez que o modelo esteja bem definido, se torna mais fácil criar regras de negócio com ele, além de facilitar a geração de CRUD com o xpert-maker.

- [Ao mapear uma entidade implemente Serializable](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#ao-mapear-uma-entidade-implemente-serializable)
- [Ao fazer o mapeamento dê preferência para o pacote javax.persistence](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#ao-fazer-o-mapeamento-d%C3%AA-prefer%C3%AAncia-para-o-pacote-javaxpersistence)
- [Chave primária? Utilize o tipo Long!](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#chave-prim%C3%A1ria-utilize-o-tipo-long)
- [Valor numérico com casas decimais? Utilize o tipo BigDecimal!](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#valor-num%C3%A9rico-com-casas-decimais-utilize-o-tipo-bigdecimal)
- [Chave primária? Prefira não usar chave composta](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#chave-prim%C3%A1ria-prefira-n%C3%A3o-usar-chave-composta)
- [Para validação de dados considere usar o BeanValidation](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#para-valida%C3%A7%C3%A3o-de-dados-considere-usar-o-beanvalidation)
- [Cada Bean Validation em seu lugar](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#cada-bean-validation-em-seu-lugar)
- [Use o @Size nas strings para delimitar o seu tamanho](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#use-o-size-nas-strings-para-delimitar-o-seu-tamanho)
- [Para tipos Date utilize o @Temporal](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#para-tipos-date-utilize-o-temporal)
- [Evite usar EAGER em mapeamentos @OneToMany ou @ManyToMany](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#evite-usar-eager-em-mapeamentos-onetomany-ou-manytomany)
- [Para forçar uma String ser maiúscula ou minúscula, altere o setter](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#para-for%C3%A7ar-uma-string-ser-mai%C3%BAscula-ou-min%C3%BAscula-altere-o-setter)
- [Sobrescreva o equals das entidades](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#sobrescreva-o-equals-das-entidades)
- [Sobrescreva o toString das entidades](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#sobrescreva-o-tostring-das-entidades)
- [Utilize @Max ou @Min para limitar valores numéricos](https://github.com/xpert-framework/xpert-framework/wiki/Boas-pr%C3%A1ticas-para-o-mapeamento-de-entidades#utilize-max-ou-min-para-limitar-valores-num%C3%A9ricos)

### Ao mapear uma entidade implemente Serializable

É considerado uma boa prática implementar a classe `Serializable` para o mapeamento do JPA, as próprias IDEs já sugerem que você faça isso, veja como é simples:

```java
@Entity
public class Pessoa implements Serializable {

    @Id
    private Long id;   
    private String nome;

}
```

### Ao fazer o mapeamento dê preferência para o pacote javax.persistence

O pacote `javax.persistence` trata da especificação, então dê preferência a ele, exemplo: você encontra a anotação `@Entity` no pacote `javax.persistence` e no `org.hibernate.annotations`, não tenha dúvida! Prefira a espeficicação.

Caso alguma anotação não possua o equivalente na especificação do JPA, ai sim você utiliza a do hibernate.

### Chave primária? Utilize o tipo Long!

O tipo `Long` (a classe e não o primitivo) gera no banco de dados tipos com maior quantidade de bytes, então ele consegue suportar valores altos.

Não utilize o long primitivo! Afinal de contas ele não pode ser nulo, e será inicializado com 0 (zero) e lidar com zero antes de persistir pode ser trabalhoso.

### Valor numérico com casas decimais? Utilize o tipo BigDecimal!

O **BigDecimal** possui muitos métodos para tratamento de valores, como arredondamento, potência, raiz e outras operações. Evite usar double (mesmo o Double classe), prefira sempre o BigDecimal.

### Chave primária? Prefira não usar chave composta

Considere usar chaves compostas preferencialmente em sistemas legados (se possível crie uma chave primária simples nele). A maneira que o JPA lida com chaves compostas torna o mapeamento bem mais complexo.

### Para validação de dados considere usar o BeanValidation

O BeanValidation é uma especificação já bem madura e bem documentada, então considere usar em seu projeto essa especificação. Ela torna o código legível e também gera as restrições a nível de banco de dados (not-null, por exemplo).

Mais informações no site da especificação:

http://beanvalidation.org/

### Cada Bean Validation em seu lugar

Utilize sabiamente o Bean Validation, usar uma restrição onde ela não é eficiente pode trazer mais problemas do que benefícios. Por exemplo, a tabela abaixo mostra os tipos recomendados para quando se quer validar a obrigatoriedade de campo:

Tipo | Anotação Recomendada | Descrição
-----|----------------------|------------
String	| @NotBlank	| `@NotBlank` é específico do **hibernate-validator** e infelizmente ainda não está na especificação do bean-validation, sua principal vantagem é que ele verifica a String usando o `trim()`. O `@NotNull` não funciona bem com Strings, pois geralmente elas não são nulas, e sim vazias.
Outros tipos (BigDecimal, Date, etc..)	| @NotNull | O `@NotNull` é um indicativo de obrigatoriedade do campo, e assim como o `@NotBlank` gera a restrição na banco de dados também, ou seja, utilize apenas quando tiver certeza da obrigatoriedade.

### Use o @Size nas strings para delimitar o seu tamanho

Quando se trabalha com o tipo varchar é interessante por questões de desempanho limitar o seu tamanho, quando não se indica o tamanho o hibernate gera o tamanho 255.
Para limitar o tamanho no mapeamente existem 2 formas:

Utilizando o `@Column`:

```java
@Column(length = 100)
private String nome;
```

Utilizando o @Size (bean validation):

```java
@Size(max = 100)
private String nome;
```

Prefira o `@Size`, já que além de ele definir o tamanho a nível de banco de dados, também irá validar o objeto seguindo a especificação do bean validation antes de ele ser persitido.

### Para tipos Date utilize o @Temporal

Para tipos Date, não esqueça de definir o tipo de data com a anotação `@Temporal`, exemplo:

```java
@Temporal(TemporalType.DATE)
private Date dataNascimento; 
```

Os tipos possíveis são: 

* TIMESTAMP (data completa)
* DATE (apenas dia, mês e ano)
* TIME (apenas hora, minuto e segundo)

### Evite usar EAGER em mapeamentos @OneToMany ou @ManyToMany

Quando se usa o EAGER sempre a query vai ser feita para se recuperar o relacionamento. Quando se trata de listas como o `@OneToMany` e o `@ManyToMany` o desempenho da aplicação pode cair muito.

### Para forçar uma String ser maiúscula ou minúscula, altere o setter

Fazer isso no setter, faz com que em qualquer lugar da aplicação em que o nome seja setado, ele fique em caixa alta/baixa.
Exemplo: forçar salvar uma pessoa sempre com o nome em caixa alta:

```java
public void setNome(String nome) {
	if (nome != null) {
		nome = nome.trim().toUpperCase();
	}
	this.nome = nome;
}
```

### Sobrescreva o equals das entidades

Já que uma entidade representa um registro no banco de dados, então é interessante sobrescrever o equals para que o objeto seja comparado pelo @Id. Ao gerar o equals pela IDE marque a propriedade que representa o identificador da sua classe.

### Sobrescreva o toString das entidades

Afinal de contas um toString que retorne `br.com.teste@Pessoa552FA2`, não diz muita coisa. Isso é importante também para o módulo de auditoria do xpert-framework, pois em relacionamentos ele irá buscar o toString da propriedade.

Dica: não coloque o toString com atributos LAZY, pois é quase certeza que em algum momento um `LazyInitializationException` irá ocorrer.

### Utilize @Max ou @Min para limitar valores numéricos

Para camos numéricos, o @Size não vai funcionar, então deve-se utilizar o @Max e @Min, o exemplo abaixo mostra um campo percentual, que não deve ultrapassar 100%:

```java
@Max(value = 100)
private BigDecimal percentual;
```

Considere ainda usar o `@DecimalMax` ou `@DecimalMin` para precisão de casas decimais, no exemplo abaixo, deve ser informado pelo menos 0,50 no campo:

```java
@DecimalMax(value = "0.50")
private BigDecimal valorMinimo;
```