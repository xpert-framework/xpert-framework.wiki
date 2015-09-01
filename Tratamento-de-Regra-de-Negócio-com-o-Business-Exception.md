- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Tratamento-de-Regra-de-Neg%C3%B3cio-com-o-Business-Exception#introdu%C3%A7%C3%A3o)
- [Validação Básica](https://github.com/xpert-framework/xpert-framework/wiki/Tratamento-de-Regra-de-Neg%C3%B3cio-com-o-Business-Exception#valida%C3%A7%C3%A3o-b%C3%A1sica)
- [Validação com Múltiplas regras](https://github.com/xpert-framework/xpert-framework/wiki/Tratamento-de-Regra-de-Neg%C3%B3cio-com-o-Business-Exception#valida%C3%A7%C3%A3o-com-m%C3%BAltiplas-regras)
- [Passagem de Parâmetros na mensagem](https://github.com/xpert-framework/xpert-framework/wiki/Tratamento-de-Regra-de-Neg%C3%B3cio-com-o-Business-Exception#passagem-de-par%C3%A2metros-na-mensagem)

## Introdução

O **BusinessException** (`com.xpert.core.exception`) é uma _Exception_ utilizada para **Regras de Negócio**.  É uma exceção utilizada em muitas partes do framework, como o `FacesMessagesUtils` e `AbstractBusinessObject`.
Considerando o arquivo de internacionalização:

```properties
business.cargaHorarioAcima=Carga horária não pode ser acima de 9h
business.dataNascimentoNaoPodeSerFutura=Data de nascimento não pode ser uma data futura
business.cargaHorariaNaoPermitida=Carga horária {0} não permitida
business.pessoaComCargaHorariaInvalida=Pessoa de nome {0} com a carga horaria inválida. Carga horária informada: {1}
```

## Validação Básica
Regras: 

1. Uma pessoa não pode ter a carga horaria acima de 9h.

```java     
public void validate(Pessoa pessoa) throws BusinessException {
	//carga horaria nao pode ultrapassar 9h
	if (pessoa.getCargaHoraria() > 9) {
		throw new BusinessException("business.cargaHorarioAcima");
	}
}
```

## Validação com Múltiplas regras
Regras:
1. Uma pessoa não pode ter a carga horaria acima de 9h.
1. A data de nascimento não pode ser uma data futura

```java  
public void validateMultipleException(Pessoa pessoa) throws BusinessException {
	BusinessException exception = new BusinessException();
   
	if (pessoa.getCargaHoraria() > 9) {
		exception.add("pessoa.business.cargaHorarioAcima");
	}
	if (pessoa.getDataNascimento().after(new Date())) {
		exception.add("pessoa.business.datanascimentoNaoPodeSerFutura");
	}
	exception.check();        
}
```

O método `exception.ckeck()` verifica se alguma exceção foi adicionada e lança a exceção.
 
## Passagem de Parâmetros na mensagem

Algumas mensagem possuem paramêtros dinâmicas. Exemplo:
“Carga horária 10h não permitida.” (Note que 10h pode ser um parâmetro informado pelo usuário).

```java
 public void validate(Pessoa pessoa) throws BusinessException {
	/*
	 * Mensagem no arquivo de internacionalizacao: Carga horária {0} não permitida.
	 * Esse parametro "{0}" espera um valor, no exemplo abaixo para uma carga horária 20 amensagem ficaria:
	 *
	 * "Carga horária 20h não permitida"
	 * 
	 */
	if (pessoa.getCargaHoraria() > 9) {
		throw new BusinessException("pessoa.business.cargaHorariaNaoPermitida", pessoa.getCargaHoraria()+"h");
	}
	
   /*
	 * Podem ser passados multiplos parametros, basta seguir a ordem dos parametros "{0}, {1}, {2}..."
	 * Uma pessoa de nome "Maria" e caraga horaria informada de 10, a mensagem ficaria:
	 *	
	 * "Pessoa de nome Maria com a carga horaria inválida. Carga horária informada: 10h"	
	 * 
	 */
	 if (pessoa.getCargaHoraria() > 9) {
		throw new BusinessException("business.pessoaComCargaHorariaInvalida", pessoa.getNome(), 
				pessoa.getCargaHoraria()+"h");
	}
}
```
 