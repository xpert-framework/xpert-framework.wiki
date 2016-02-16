Componente para bloquear a tela e adicionar eventos quando a requisição for o download de algum arquivo. Ele pode ser utilizado com `commandButton`, `commandLink `do JSF ou Primefaces. Sendo para o primefaces assim como o componente confirmation o commandLink apresenta um comportamento diferente.
Para gerar o download deve ser chamado o método `FacesUtils.download()`.

**Atributos**

Nome | Valor Padrão | Tipo | Descrição
----------|-----------|-------|-----------|
showModal | true | Boolean | Define a tela deve ser bloqueada enquanto a requisição é completa
message	| Carregando | String | Define a mensagem a ser exibida enquanto a tela é bloqueada.
onstart	| | String | Javascript a ser executado ao iniciar a requisição
oncomplete | | String |Javascript a ser executado ao finalizar a requisição
Utilização
Usando commandButton do JSF:
```xml
<h:commandButton action="#{downloadMB.download}" value="Download">  
    <x:download/>  
</h:commandButton>  
```
Classe `DownloadMB.java`:
```java
public class DownloadMB {
    
    public void download() throws IOException, InterruptedException {
        String fileContent = "This is xpert-framework";
        //wait 5s
        Thread.sleep(5000);
        FacesUtils.download(fileContent.getBytes(), "text/plain", "file.txt");
    }
}
```
<h2 id="filter-on-enter">Filter On Enter</h2>
Componente para limitar a consulta do componente dataTable do primefaces quando se utiliza a opção `filterBy` da coluna a ser realizada apenas quando se aperta o _Enter_.