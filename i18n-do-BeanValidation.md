- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/i18n-do-BeanValidation#introdu%C3%A7%C3%A3o)
- [Configuração](https://github.com/xpert-framework/xpert-framework/wiki/i18n-do-BeanValidation#configura%C3%A7%C3%A3o)
- [Como é feita a internacionalização](https://github.com/xpert-framework/xpert-framework/wiki/i18n-do-BeanValidation#como-%C3%A9-feita-a-internacionaliza%C3%A7%C3%A3o)
- [Tipos de validações suportadas](https://github.com/xpert-framework/xpert-framework/wiki/i18n-do-BeanValidation#tipos-de-valida%C3%A7%C3%B5es-suportadas)



## <a name="introducao"></a>Introdução

A api 2.0 do jsf trouxe integração automática com a especificação **BeanValidation** (**JSR 303**). Essa integração facilitou muito a utilização das anotaçãoes do bean validation em projetos que utilizam JSF.
O problema dessa integração é que as mensagens não são formatadas para um determinado atributo, por exemplo, uma classe Person com o atributo name anotado com `@NotNull`, o jsf exibiria a mensagem “value is required”, ou seja, é uma mensagem genérica.
Nesse exemplo o ideal seria exibir "Name is required" e melhor ainda exibir "Nome é obrigatório" no caso do Locale `pt_BR`.
Diante desse problema o xpert-framework disponibiliza um Interpolator próprio para tratar essas mensagens, sendo que essa classe é uma implementação da classe `javax.validation.MessageInterpolator` da api do java-ee e uma implementação do BeanValidator que é filha de `javax.faces.validator.BeanValidator`.

## Configuração

Para indicar o _interpolator_ do xpert-framework deve ser criado o arquivo **validation.xml** que é um arquivo de configuração próprio da api validation do java-ee dentro da pasta **META-INF** e indicar a classe `com.xpert.i18n.CustomInterpolator`.
Exemplo:

```xml
<validation-config xmlns="http://jboss.org/xml/ns/javax/validation/configuration"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://jboss.org/xml/ns/javax/validation/configuration validation-configuration-1.0.xsd">
    <message-interpolator>com.xpert.i18n.CustomInterpolator</message-interpolator>
</validation-config>
```
  
Com o interpolator configurado, é necessário indicar o resource bundle a ser utilizado pelo xpert framework, ele pode ser indicado através do xpert-config.xml na seção resource-bundle.
Para que o jsf reconheça o novo validador é necessário sobrescrever no faces-config.xml o BeanValidator:

```xml
<validator>
    <validator-class>com.xpert.core.validation.BeanValidator</validator-class>
    <validator-id>javax.faces.Bean</validator-id>
</validator>
```

## Como é feita a internacionalização

O nome do campo se baseia na seguinte lógica:
`Nome simples da classe` concatenado com `"." (ponto)` concatenado com o `nome do atributo`.
O nome da classe deve iniciar com minúsculo (lower camel case).
Considerando a classe Person abaixo o com atributo name:

```java
@Entity
public class Person {
 
    @NotBlank
    private String name;
   
}
```

O arquivo de internacionalização ficaria:

pt_BR (Português do Brasil)
```
person.name=Nome
```

en (Inglês)
```
person.name=Name
```

Assim a mensagem ficaria: **Nome é Obrigatório**
Para colocar uma mensagem personalizada basta adicionar o atributo message na anotação. Exemplo:

```java
@Entity
public class Person{
 
    @NotBlank(message="Name is required. This is a custom message")
    private String name;
   
}
```

## Tipos de validações suportadas

Algumas das validações da especificação são suportadas e além delas algumas do hibernate-validator também. Algumas validações valores podem ser definidos, como é o caso do @Size onde pode-se indicar o min e o max, a mensagem gerada seria algo do tipo _"Valor deve possuir no máximo ${min} caracteres e no máximo {max}"_

**Java-ee api**
* NotNull
* Max
* Min
* Size
* DecimalMax
* DecimalMin
* Past
* Future

**Hibernate validator**
* NotBlank
* NotEmpty
* Email
* Range
* URL

Para mais informações sobre cada tipo de validação é importante consultar a especificação, pois a parte de validação é feita a através dela e suas específicas implementações e o xpert-framework fica a cargo apenas a formatação das mensagens.