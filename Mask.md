O componente **mask**, serve para inserir máscara no componente p:calendar, esse componente só passou a usar máscara a partir da versão 5.x do primefaces. Basicamente ele pega o formato de data atribuído para o componente e apartir dele é gerado uma máscara.
Por exemplo o padrão dd/MM/yyyy gera a máscara 99/99/9999, o padrão HH:mm gera  a máscara 99:99.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
placeHolder | _ (underline) | String | Assim como no `p:inputMask` o placeHolder serve para colocar um caractere que indica a máscara ao se colocar foco no campo.

**Utilização**

Utilizando o pattern dd/MM/yyyy (dia - mês - ano):
```xml
<p:calendar value="#{pessoaMB.entity.date}"  showOn="button" pattern="dd/MM/yyyy" >
	<x:mask/>
</p:calendar>
```
Utilizando o pattern HH:mm (hora - minuto):
```xml
<p:calendar value="#{pessoaMB.entity.date}"  showOn="button" pattern="HH:mm" >
	<x:mask/>
</p:calendar>
```