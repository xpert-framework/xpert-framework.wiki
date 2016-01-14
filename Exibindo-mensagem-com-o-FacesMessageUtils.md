- [Utilização Básica](https://github.com/xpert-framework/xpert-framework/wiki/Exibindo-mensagem-com-o-FacesMessageUtils#utiliza%C3%A7%C3%A3o-b%C3%A1sica)
- [Passagem de Parâmetros na mensagem](https://github.com/xpert-framework/xpert-framework/wiki/Exibindo-mensagem-com-o-FacesMessageUtils#passagem-de-par%C3%A2metros-na-mensagem)
- [Business Exception em um FacesMessagesUtils](https://github.com/xpert-framework/xpert-framework/wiki/Exibindo-mensagem-com-o-FacesMessageUtils#business-exception-em-um-facesmessagesutils)
- [Verificação se existe mensagem adicionada](https://github.com/xpert-framework/xpert-framework/wiki/Exibindo-mensagem-com-o-FacesMessageUtils#verifica%C3%A7%C3%A3o-se-existe-mensagem-adicionada)

## Utilização Básica

**FacesMessageUtils** `com.xpert.faces.utils` é uma classe de utilitários para exibição de mensagens na View.

Informação
```java
FacesMessageUtils.info("mensagem");
```
Warning
```java
FacesMessageUtils.warning("mensagem");
```
Erro
```java
FacesMessageUtils.error("mensagem");
```
Fatal
```java
FacesMessageUtils.fatal("mensagem");
```

## Passagem de Parâmetros na mensagem

Considerando o arquivo de internacionalização:
```properties
pessoa.business.cargaHorariaNaoPermitida=Carga horária {0} não permitida
```
Chamada da mensagem:
```java
FacesMessageUtils.error("pessoa.business.cargaHorariaNaoPermitida", 7+"h");
```

## Business Exception em um FacesMessagesUtils

Um Business Exception pode ser passado para exibição no FacesMessagesUtils. 
Caso essa exception possua várias mensagens, o resultado renderizado será uma lista de mensagens.

```java
public void save(Pessoa pessoa){
	try {
		validate(pessoa);
	} catch (BusinessException ex) {
		FacesMessageUtils.error(ex);
	}
}
```
## Verificação se existe mensagem adicionada

Para verificar se existe mensagem adicionada no `FacesContext`, pode-se utlizar o método `hasMessage()`:

```java
FacesMessageUtils.hasMessage()
```

Para verificar se existe mensagem de um Severity específico, pode-se passar o o FacesMessages.Severity por parâmatro:

```java
FacesMessageUtils.hasMessage(FacesMessage.SEVERITY_INFO)
```

