Componente para inserir mascara para valores numéricos. Útil por exemplo para valores monetários.

**Atributos**

Possui basicamente os mesmos atribustos de um inputText, adicionando os seguinte componentes:

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
allowNegative | false | Boolean	| Indica se podem ser informados valores negativos (deve-se pressionar a tecla ‘–‘ )
limit | 15 | Integer | Quantidade limite de casas numéricas (decimais e interias)
centsSeparator	| Conforme o Locale | String | Separador de centésimos
thousandsSeparator | Conforme o Locale	| String | Separador de milhares
centsLimit | 2 | Integer | Quantidades limite de números não inteiros

**Utilização**

Utilização Básica:
```xml
<x:inputNumber value="#{bean.value}" />  
```
Aceitando números negativos:
```xml
<x:inputNumber value="#{bean.value}" allowNegative="true"/>
```