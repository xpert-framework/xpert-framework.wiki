Para consultas genéricas o xpert-framework disponibiliza a classe `FindAllBean`, através dela é possível fazer consultas das entidades mapeadas.
Ele é muito útil por exemplo na geração de código do módulo xpert-maker, onde para os atributos mapeados com `@ManyToOne` ou `@ManyToMany` são criados componentes `h:selectOne`, e eles já são preenchidos do banco de dados.

**Exemplo de implementação**

O exemplo a seguir mostra um ManagedBean do escope de visão, e nele é mapeado a classe _Group_. Ao criar uma classe filha dela é necessário sobrescrever o método `getClassModel`. 
Esse classModel pode ser usado para indicar a ordenação da entidade recuperada, nesse caso group será ordenado pelo atributo description.

```java
@ManagedBean
@ViewScoped
public class FindAllBean extends com.xpert.faces.bean.FindAllBean {

    private static final Map<Class, ClassModel> MODEL = new HashMap<Class, ClassModel>();

    static {
        MODEL.put(Group.class, new ClassModel("description"));
    }

    @Override
    public Map<Class, ClassModel> getClassModel() {
        return MODEL;
    }
}
```

No `classModel` é possível ainda indicar o label a ser utilizado na exibição quando o retorno é uma lista do objeto `SelectItem`. O retorno SelectItem é utilizado por exemplo do atributo `filterOptions` da coluna do dataTable do primefaces.

**Exemplo de utilização**

Pode ser utilizado para preencher combox na tag selectItens:
```xml
<h:selectOneMenu value="#{bean.country}" converter="entityConverter" >  
    <f:selectItems value="#{findAllBean.get(classMB.country)}" var="country" 
                   itemLabel="#{country.name}" />  
</h:selectOneMenu>
```

Pode ser utilizado no `filterOptions` do dataTable do primefaces, sendo que para esse caso deve retornar uma lista de select item e deve-se utilizar o método `getSelect`:

```xml
<p:column headerText="#{msg['person.status']}" sortBy="#{person.status}"
          filterBy="#{person.status}"
          filterOptions="#{findAllBean.getSelect(classMB.status)}">
    <h:outputText value="#{person.status}"/>
</p:column>
```
Muito da geração de código fornecida pelo `xpert-maker` faz referência a esse findAllBean, e ele deve ser considerado apenas como um utilitário genérico, lógicas mais complexas de recuperação de dados não devem ser feitas nele.