- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Criando-um-combobox-aninhado-de-Estado-e-Cidade#introdu%C3%A7%C3%A3o)
- [Criando as classe Modelo](https://github.com/xpert-framework/xpert-framework/wiki/Criando-um-combobox-aninhado-de-Estado-e-Cidade#criando-as-classe-modelo)
- [Geração do CRUD](https://github.com/xpert-framework/xpert-framework/wiki/Criando-um-combobox-aninhado-de-Estado-e-Cidade#gera%C3%A7%C3%A3o-do-crud)
- [Alterando o formulário para inserir o combo aninhado](https://github.com/xpert-framework/xpert-framework/wiki/Criando-um-combobox-aninhado-de-Estado-e-Cidade#alterando-o-formul%C3%A1rio-para-inserir-o-combo-aninhado)

## Introdução

Neste exemplo será mostrado como fazer um combobox aninhado de **Estado** (UF) e **Cidade**, onde ao selecionar o Estado o combobox de cidades será carregado conforme o item selecionado.

Para isso será utilizado o `h:selectOneMenu` (serão os combobox), `p:ajax` (para executar o ajax ao mudar o estado) e o `x:initializer` (para carregar a lista de cidades mapeada como LAZY).

## Criando as classe Modelo

**Estado.java**

```java
import java.io.Serializable;
import java.util.List;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.OneToMany;
import javax.persistence.SequenceGenerator;
import javax.validation.constraints.Size;
import org.hibernate.validator.constraints.NotBlank;

@Entity
public class Estado implements Serializable {

    @Id
    @SequenceGenerator(name = "Estado", allocationSize = 1, sequenceName = "estado_id_seq")
    @GeneratedValue(generator = "Estado")
    private Long id;

    @NotBlank
    private String nome;

    @Size(max = 2)
    @NotBlank
    private String sigla;
    
    @OneToMany(mappedBy = "estado")
    private List<Cidade> cidades;

    //Atenção! gerar os getters e setters pela IDE
    //sobrescrever o equals e hashcode, marcando apenas o campo "id"

    @Override
    public String toString() {
        return sigla;
    }

}
```

**Cidade.java**


```java
import java.io.Serializable;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.ManyToOne;
import javax.persistence.SequenceGenerator;
import javax.validation.constraints.NotNull;
import org.hibernate.validator.constraints.NotBlank;

@Entity
public class Cidade implements Serializable {

    @Id
    @SequenceGenerator(name = "Cidade", allocationSize = 1, sequenceName = "cidade_id_seq")
    @GeneratedValue(generator = "Cidade")
    private Long id;

    @NotBlank
    private String nome;

    @NotNull
    @ManyToOne
    private Estado estado;

    public Cidade() {
        estado = new Estado();
    }

    //Atenção! gerar os getters e setters pela IDE
    //sobrescrever o equals e hashcode, marcando apenas o campo "id"

    @Override
    public String toString() {
        return nome;
    }

}
```

Nesse exemplo a classe **Fornecedor.java** usará a **Cidade.java**:

```java
import java.io.Serializable;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.ManyToOne;
import javax.persistence.SequenceGenerator;
import javax.validation.constraints.NotNull;
import org.hibernate.validator.constraints.NotBlank;

@Entity
public class Fornecedor implements Serializable {

    @Id
    @SequenceGenerator(name = "Fornecedor", allocationSize = 1, sequenceName = "fornecedor_id_seq")
    @GeneratedValue(generator = "Fornecedor")
    private Long id;

    @NotBlank
    private String nome;

    @NotNull
    @ManyToOne
    private Cidade cidade;

    public Fornecedor() {
        cidade = new Cidade();
    }
    
    //Atenção! gerar os getters e setters pela IDE
    //sobrescrever o equals e hashcode, marcando apenas o campo "id"


    @Override
    public String toString() {
        return nome;
    }

}

```

Observação é importante em `Cidade.java` que no construtor seja feito um `estado = new Estado;` e em `Fornecedor.java` seja feito o `cidade = new Cidade();` isso evita que o lance um `target unreachable 'null' returned null`.

Não esqueça de gerar os getters e setters das classes. Com relação ao `equals` e `hashcode`, eles são importantes e devem ser sobrescritos (pela IDE basta marcar o campo `id` para geração dos mesmos).

## Geração do CRUD

Nesse exemplo será gerado um CRUD para a classe `Fornecedor.java`, sendo assim basta seguir [esse tutorial](https://github.com/xpert-framework/xpert-framework/wiki/Gera%C3%A7%C3%A3o-de-C%C3%B3digo-(CRUD)-com-o-Xpert-Maker#utiliza%C3%A7%C3%A3o-b%C3%A1sica-via-componente-swing) para utilização do **xpert-maker**.

Após a geração do CRUD, alterar as seguintes classes:

**ClassMB.java**

Adicionar o seguinte método:

```java
public Class getEstado() {
   return Estado.class;
}
```

**FindAllBean.java**

Adicionar no bloco static as seguintes classes:

```java
put(Cidade.class, "nome");
put(Estado.class, "sigla");
```

## Alterando o formulário para inserir o combo aninhado

Por padrão o xpert-framwork ao gerar o CRUD vai inserir apenas um combobox (`h:selectOneMenu`) com uma lista geral de cidades, o que não é algo muito amigável. Então vamos alterar e transformar em 2 combos, o primeiro com os estados e o segundo com as cidades do estado selecionado.

Para isso apague o combobox gerado automaticamente e insera os 2 combos abaixo:

```xml
<div class="form-group col-lg-1 col-md-6 col-sm-6 col-xs-12">
	<h:outputLabel for="estado" value="* Estado:" />
	<h:selectOneMenu id="estado" value="#{fornecedorMB.entity.cidade.estado}" converter="entityConverter" styleClass="form-control" >
		<p:ajax process="@this" update="cidade"/>
		<f:selectItem itemLabel="#{xmsg['select']}" />
		<f:selectItems value="#{findAllBean.get(classMB.estado)}" 
					   var="estado"
					   itemLabel="#{estado.sigla}"/>
	</h:selectOneMenu>
</div>
<div class="form-group col-lg-4 col-md-6 col-sm-6 col-xs-12">
	<h:outputLabel for="cidade" value="* #{msg['fornecedor.cidade']}:" />
	<h:selectOneMenu id="cidade" value="#{fornecedorMB.entity.cidade}" converter="entityConverter" styleClass="form-control" >
		<f:selectItem itemLabel="#{xmsg['select']}" />
		<f:selectItems value="#{fornecedorMB.entity.cidade.estado.cidades}" 
					   var="cidade"
					   itemLabel="#{cidade.nome}">
			<x:initializer/>
		</f:selectItems>
	</h:selectOneMenu>
</div>
```

Note que o trecho acima utiliza as classes CSS do bootstrap para deixar o layout responsivo.

O segredo do combo aninhado é a presença do componente `x:initializer` dentro do `f:selectItems`, isso faz com que o famoso `LazyInitializationException` não aconteça, pois ele trata os objetos que são _lazy_ e gerar a consulta no banco de dados através do hibernate.
