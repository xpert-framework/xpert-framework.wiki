- [Qual versão do primefaces usar?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#qual-vers%C3%A3o-do-primefaces-usar)
- [A dependência do xpert-framework do primefaces é diferente da que eu quero usar, como fazer?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#a-depend%C3%AAncia-do-xpert-framework-do-primefaces-%C3%A9-diferente-da-que-eu-quero-usar-como-fazer)
- [Não consigo compilar o meu projeto maven, pois ele não consegue baixar o xpert-framework, o que há de errado?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#n%C3%A3o-consigo-compilar-o-meu-projeto-maven-pois-ele-n%C3%A3o-consegue-baixar-o-xpert-framework-o-que-h%C3%A1-de-errado)
- [Encontrei um bug no framework, como corrigir?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#encontrei-um-bug-no-framework-como-corrigir)
- [MySQL, SQL Sever, Oracle, PostgreSQL, qual é suportado pelo xpert-framework?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#mysql-sql-sever-oracle-postgresql-qual-%C3%A9-suportado-pelo-xpert-framework)
- [É possível utilizar o eclipse link no lugar do hibernate?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#%C3%89-poss%C3%ADvel-utilizar-o-eclipse-link-no-lugar-do-hibernate)
- [Já tenho um banco criado, porém não tenho o mapeamento JPA do modelo, o xpert-framework vai gerar?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#j%C3%A1-tenho-um-banco-criado-por%C3%A9m-n%C3%A3o-tenho-o-mapeamento-jpa-do-modelo-o-xpert-framework-vai-gerar)
- [No primefaces 5.x o dataTable está com um layout estranho, é por causa do xpert-framework?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#no-primefaces-5x-o-datatable-est%C3%A1-com-um-layout-estranho-%C3%A9-por-causa-do-xpert-framework)
- [Como entrar em contato com a Xpert Sistemas?](https://github.com/xpert-framework/xpert-framework/wiki/FAQ#como-entrar-em-contato-com-a-xpert-sistemas)


### Qual versão do primefaces usar?

Essa é uma decisão do próprio desenvolvedor, o xpert-framework suporta as versões 3, 4 e 5 do primefaces.

### A dependência do xpert-framework do primefaces é diferente da que eu quero usar, como fazer?

O xpert-framework importa o primefaces apenas para compilação do código, a versão considerada no seu projeto é que você importar, assim no xpert-framework pode ser a 4.0 e no seu projeto ser a 3.5, não tem problema, a versão final será a **3.5**.

### Não consigo compilar o meu projeto maven, pois ele não consegue baixar o xpert-framework, o que há de errado?

Até a presente versão, o framework ainda não está no maven central, assim talvez seja necessário instalar manualmente o **xpert-framework.jar** no seu repositório.

**Opção 1: Adicionar o repositório do xpert-framework**

Adicione no `pom.xml` o repositório do xpert-framework

```xml
<repository>
    <id>xpert-framework</id>
    <name>xpert-framework</name>
    <url>http://xpert-framework.github.io/maven/</url>
</repository>
```

**Opção 2: Baixar e instalar manualmente o framework**

O framework pode ser baixado [aqui](https://github.com/xpert-framework/xpert-framework/wiki#downloads)



### Encontrei um bug no framework, como corrigir?

Cadastre o bug no github através do link https://github.com/xpert-framework/xpert-framework/issues, é interessante que seja explicado o que aconteceu, e se possível, com  trechos de código, assim facilita as correções.

### MySQL, SQL Sever, Oracle, PostgreSQL, qual é suportado pelo xpert-framework?

Qualquer banco é suportado, desde que ele possua um driver JDBC, e seja compatível a especificação do JTA. O projeto criado do arquétipo é voltado para o postgres, mas nada impede que seja configurado para outro banco.

### É possível utilizar o eclipse link no lugar do hibernate?

Até a versão atual, apenas o hibernate é suportado.

### Já tenho um banco criado, porém não tenho o mapeamento JPA do modelo, o xpert-framework vai gerar?

Não. Essa geração deve ser feita através de ferramentas de engenharia reversa, como as próprias IDEs (O Netbeans por exemplo, possui uma ferramenta de engenharia reversa).

### No primefaces 5.x o dataTable está com um layout estranho, é por causa do xpert-framework?

Não. Na versão **5.0** do primefaces o CSS da tabela foi mudado para `table-layout: fixed`, isso pode causar algumas quebras na tabela, principalmente se utilizar o bootstrap. A solução é sobrescrever essa propriedade via CSS. Exemplo:
```css
.ui-datatable table{
	table-layout: auto;
}
```

### Como entrar em contato com a Xpert Sistemas?

Entre em contato através do site http://www.xpertsistemas.com.br/