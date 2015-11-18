## Introdução

Neste exemplo será mostrado como fazer um combobox aninhado de **Estado** (UF) e **Cidade**, onde ao selecionar o Estado o combobox de cidades será carregado conforme o item selecionado.

Para isso será utilizado o `h:selectOneMenu` (serão os combobox), `p:ajax` (para executar o ajax ao mudar o estado) e o `x:initializer` (para carregar a lista de cidades mapeada como LAZY).

## Criando as classe Modelo

**Estado.java**

```java
package com.xpertsistemas.projetoteste.modelo.exemplo;

import java.io.Serializable;
import java.util.List;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.OneToMany;
import javax.persistence.SequenceGenerator;
import javax.validation.constraints.Size;
import org.hibernate.validator.constraints.NotBlank;

/**
 *
 * @author ayslan.sousa
 */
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

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getSigla() {
        return sigla;
    }

    public void setSigla(String sigla) {
        this.sigla = sigla;
    }

    public List<Cidade> getCidades() {
        return cidades;
    }

    public void setCidades(List<Cidade> cidades) {
        this.cidades = cidades;
    }
    

    @Override
    public int hashCode() {
        int hash = 7;
        hash = 29 * hash + (this.id != null ? this.id.hashCode() : 0);
        return hash;
    }

    @Override
    public boolean equals(Object obj) {
        if (obj == null) {
            return false;
        }
        if (getClass() != obj.getClass()) {
            return false;
        }
        final Estado other = (Estado) obj;
        if (this.id != other.id && (this.id == null || !this.id.equals(other.id))) {
            return false;
        }
        return true;
    }

    @Override
    public String toString() {
        return sigla;
    }

}
```

**Cidade.java**


```java
package com.xpertsistemas.projetoteste.modelo.exemplo;

import java.io.Serializable;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.ManyToOne;
import javax.persistence.SequenceGenerator;
import javax.validation.constraints.NotNull;
import org.hibernate.validator.constraints.NotBlank;

/**
 *
 * @author ayslan.sousa
 */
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

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public Estado getEstado() {
        return estado;
    }

    public void setEstado(Estado estado) {
        this.estado = estado;
    }

    @Override
    public int hashCode() {
        int hash = 7;
        hash = 29 * hash + (this.id != null ? this.id.hashCode() : 0);
        return hash;
    }

    @Override
    public boolean equals(Object obj) {
        if (obj == null) {
            return false;
        }
        if (getClass() != obj.getClass()) {
            return false;
        }
        final Cidade other = (Cidade) obj;
        if (this.id != other.id && (this.id == null || !this.id.equals(other.id))) {
            return false;
        }
        return true;
    }

    @Override
    public String toString() {
        return nome;
    }

}
```

Classe **Fornecedor.java** de exemplo que usará a Cidade:

```java

package com.xpertsistemas.projetoteste.modelo.exemplo;

import java.io.Serializable;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;
import javax.persistence.ManyToOne;
import javax.persistence.SequenceGenerator;
import javax.validation.constraints.NotNull;
import org.hibernate.validator.constraints.NotBlank;

/**
 *
 * @author ayslan.sousa
 */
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
    
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getNome() {
        return nome;
    }

    public void setNome(String nome) {
        this.nome = nome;
    }

    public Cidade getCidade() {
        return cidade;
    }

    public void setCidade(Cidade cidade) {
        this.cidade = cidade;
    }

    @Override
    public int hashCode() {
        int hash = 7;
        hash = 23 * hash + (this.id != null ? this.id.hashCode() : 0);
        return hash;
    }

    @Override
    public boolean equals(Object obj) {
        if (obj == null) {
            return false;
        }
        if (getClass() != obj.getClass()) {
            return false;
        }
        final Fornecedor other = (Fornecedor) obj;
        if (this.id != other.id && (this.id == null || !this.id.equals(other.id))) {
            return false;
        }
        return true;
    }


    @Override
    public String toString() {
        return nome;
    }

}

```

Observação é importante em `Cidade.java` que no construtor seja feito um `estado = new Estado;` e em `Fornecedor.java` seja feito o `cidade = new Cidade();` isso evita que o lance um `target unreachable 'null' returned null`.

Com relação ao `equals` e `hashcode`, eles foram sobrescritos usando o NetBeans (marcando apenas o campo `id` para geração dos mesmos).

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

Por padrão o xpert-framwork ao gerar o CRUD vai inserir apenas um combobox (h:selectOneMenu) com uma lista geral de cidades, o que não é algo muito amigável. Então vamos alterar e transformar em 2 combos, o primeiro com os estados e o segundo com as cidades do estado selecionado.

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

...
(Tutorial em andamento)