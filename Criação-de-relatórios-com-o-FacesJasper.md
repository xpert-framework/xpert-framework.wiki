Para criar relatórios jasperreports pode-se utilizar a classe **FacesJasper** (`com.xpert.faces.utils`).
Exemplo de criação de um relatório:

```java
FacesJasper.createJasperReport(dataSource, parameters,  "WEB-INF/reports/report.jasper", "report.pdf"); 
```

A geração de relatório gera um download de arquivo, então ela pode ser combinada com o componente `download`, isso causa uma melhor experiência ao usuário, pois este componente bloqueia a tela enquanto o download é gerado:

Exemplo:

```xml
<p:commandButton value="Create Report" action="#{reportMB.generateReport}" ajax="false">
   <x:download/>
</p:commandButton>
```

Para componentes ajax, com `commandLink` e `commandButton` do primefaces, é necessário especificar `ajax="false"`, visto que um download não pode ser ajax.
 