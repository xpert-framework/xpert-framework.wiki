- [DateUtils (Utilitário para operações com data)](https://github.com/xpert-framework/xpert-framework/wiki/Utilit%C3%A1rios#dateutils-utilit%C3%A1rio-para-opera%C3%A7%C3%B5es-com-data)
- [CollectionsUtils (Utilitário para operações com coleções)](https://github.com/xpert-framework/xpert-framework/wiki/Utilit%C3%A1rios#collectionsutils-utilit%C3%A1rio-para-opera%C3%A7%C3%B5es-com-cole%C3%A7%C3%B5es)
- [PrimeFacesUtils (Utilitário para o primefaces)](https://github.com/xpert-framework/xpert-framework/wiki/Utilit%C3%A1rios#primefacesutils-utilit%C3%A1rio-para-o-primefaces)

## DateUtils (Utilitário para operações com data)

A classe **DateUtils** possui alguns métodos utilitários para operações com data, abaixo, são listados os métodos da classe:

Método| Retorno | Descrição
----------|-----------|------------------|
**dateToString** | String | Retorna a data formatada no padrão passado
**getAge** | int |	Retorna a idade (em anos) baseda na data atual e a data passada por parametro
**getDay** | int |	Retorna o dia da data passada por parâmetro
**getFirstDayInYear** | Date | Retorna um Date representado o primeiro dia do ano passado por parâmetro
**getLastDayInYear** | java.util.Date |Retorna um Date representado o último dia do ano passado por parâmetro
**getMonth** | int | Retorna o mês da data passada por parâmetro (considerando janeiro = 0)
**getYear**	 | int | Retorna o ano da data passada por parâmetro
**removeTime** | java.util.Date | Retorna a data sem hora, minuto, segundo e milisegundos
**stringToCalendar** | java.util.Calendar |	Retorna um Calendar da data passada por parâmetro convertendo-a de String para Calendar
**stringToDate**| java.util.Date |Retorna um Date da data passada por parâmetro convertendo-a de String para Date

## CollectionsUtils (Utilitário para operações com coleções)

A classe **CollectionsUtils** possui alguns métodos utilitários para operações com coleções.
Os métodos de ordenação de listas dessa classe se baseiam nas bibliotecas `commons-collections` e `commons-beanutils`, assim é necessário possuí-las no classpath. 
Abaixo, são listados os métodos da classe:

Método | Retorno | Descrição
----------|-----------|------------------|
**orderAsc** | void	| Ordena o sentido crescente (ASC) a lista passada por parâmetro. Considerando que o bean Pessoa.java, possui o atributo nome, para fazer a ordenação por nome seria: ```CollectionsUtils.orderAsc(pessoas, "nome");``` O segundo parâmetro é a ordenação do campo. 
**orderDesc** | void | Ordena o sentido decrescente (DESC) a lista passada por parâmetro. Considerando que o bean Pessoa.java, possui o atributo nome, para fazer a ordenação por nome seria: ``` CollectionsUtils.orderDesc(pessoas, "nome");``` O segundo parâmetro é a ordenação do campo.
**order** | void | Ordena o sentido ASC ou DESC a lista passada por parâmetro. Esse método é útil quando se quer utilizar ordenação por mais de um campo. Considerando que o bean Pessoa.java, possui o atributo nome e id, para fazer a ordenação por nome e id (desc) seria: ```CollectionsUtils.order(pessoas, "nome ASC, id DESC");``` O segundo parâmetro é a ordenação do campo, quando não se passar ASC ou DESC, o ASC por padrão será definido.


## PrimeFacesUtils (Utilitário para o primefaces)

A classe **PrimeFacesUtils** possui métodos utilitários para o framework primefaces.

Método | Retorno | Descrição
----------|-----------|------------------|
**showDialog** | void | <p>Abre um `p:dialog`, este método é compatível com versões mais antigas do primefaces onde antes era apenas `widgetDialog.show()` e agora é `PF('widgetDialog').show()`, essa já distinção o próprio xpert-framework já faz.</p> <p>Abrir um dialog definido como `widgetVar="pessoaDialog"`: <br/> `PrimeFacesUtils.showDialog("pessoaDialog");`</p>
**closeDialog** | void | <p>Fecha um `p:dialog`, este método é compatível com versões mais antigas do primefaces onde antes era apenas `widgetDialog.hide()` e agora é `PF('widgetDialog').hide()`, essa já distinção o próprio xpert-framework já faz.</p> <p>Fechar um dialog definido como `widgetVar="pessoaDialog"`: <br/> `PrimeFacesUtils.closeDialog("pessoaDialog");`</p>