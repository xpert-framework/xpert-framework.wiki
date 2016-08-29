Algumas dependencias sao necessarias para o **xpert-framework**, elas estao listadas abaixo:

* commons-beanutils
* commons-io
* commons-collections
* freemarker
* primefaces 3.x, 4.x ou 5.x
* javaee-api
* hibernate 4.x
* jasperreports (apenas se for utilizar a classe FacesJasper)
* primefaces-extensions (apenas se for utilizar o dataTableExporter)

Para a utilizacao o componente **pdfPrinter**, sao necessarias as seguintes dependencias:

* flying-saucer-core 9.0.7
* flying-saucer-pdf-itext5 9.0.7
* batik-transcoder 1.7 (para a geracao de SVG)
* itext 2.1.7
* fop 1.0
* htmlcleaner 2.10
* jsoup 1.8.1

Muitos dos componentes visuais do xpert-framework utilizam o primefaces 3.x, 4.x ou 5.x, por isso e importante o projeto possui-lo, para Classes utilitarias e outros componentes nao visuais sua dependencia nao e necessaria.

É importante ressaltar que apenas a versao 4.x do hibernate e suportada, isso ocorre devido a mudanca da estrutura da versao 3 para a 4, um exemplo disso e a mudança de nome de alguns pacotes.

Abaixo segue as dependencias para projetos maven, essas dependencias devem ser inseridas no `pom.xml`:

```xml
<dependency> 
    <groupId>org.primefaces</groupId> 
    <artifactId>primefaces</artifactId> 
    <version>5.2</version> 
</dependency> 
<dependency> 
    <groupId>org.primefaces.extensions</groupId> 
    <artifactId>primefaces-extensions</artifactId> 
    <version>3.0.0</version> 
</dependency> 
<dependency> 
    <groupId>org.hibernate</groupId> 
    <artifactId>hibernate-core</artifactId> 
    <version>4.0.0.Final</version> 
</dependency> 
<dependency> 
    <groupId>org.hibernate</groupId> 
    <artifactId>hibernate-entitymanager</artifactId> 
    <version>4.0.0.Final</version> 
</dependency> 
<dependency> 
    <groupId>org.hibernate.javax.persistence</groupId> 
    <artifactId>hibernate-jpa-2.0-api</artifactId> 
    <version>1.0.1.Final</version> 
</dependency> 
<dependency> 
    <groupId>org.hibernate</groupId> 
    <artifactId>hibernate-validator</artifactId> 
    <version>4.2.0.Final</version> 
</dependency> 
<dependency> 
    <groupId>freemarker</groupId> 
    <artifactId>freemarker</artifactId> 
    <version>2.3.8</version> 
</dependency> 
<dependency> 
    <groupId>commons-io</groupId> 
    <artifactId>commons-io</artifactId> 
    <version>2.2</version> 
</dependency> 
<dependency> 
    <groupId>commons-beanutils</groupId> 
    <artifactId>commons-beanutils</artifactId> 
    <version>1.8.0</version> 
</dependency> 
<dependency> 
    <groupId>commons-collections</groupId> 
    <artifactId>commons-collections</artifactId> 
    <version>3.2.1</version> 
</dependency>
```

Dependências para o componente **pdfPrinter**:

```xml
<dependency>
	<groupId>org.jsoup</groupId>
	<artifactId>jsoup</artifactId>
	<version>1.8.1</version>
</dependency>
<dependency>
	<groupId>net.sourceforge.htmlcleaner</groupId>
	<artifactId>htmlcleaner</artifactId>
	<version>2.10</version>
</dependency>
<dependency>
	<groupId>org.xhtmlrenderer</groupId>
	<artifactId>flying-saucer-core</artifactId>
	<version>9.0.7</version>
</dependency>
<dependency>
	<groupId>org.xhtmlrenderer</groupId>
	<artifactId>flying-saucer-pdf-itext5</artifactId>
	<version>9.0.7</version>
</dependency>
<dependency>
	<groupId>org.apache.xmlgraphics</groupId>
	<artifactId>batik-transcoder</artifactId>
	<version>1.7</version>
	<exclusions>
		<exclusion>
			<groupId>xalan</groupId>
			<artifactId>xalan</artifactId>
		</exclusion>
	</exclusions>
</dependency>
<dependency>
	<groupId>org.apache.xmlgraphics</groupId>
	<artifactId>fop</artifactId>
	<version>1.0</version>
</dependency>
 <dependency>
            <groupId>commons-net</groupId>
            <artifactId>commons-net</artifactId>
            <version>3.3</version>
        </dependency>
```

Pode ser necessário ainda excluir a lib **dom4j** no `pom.xml` para evitar duplicidade. Ela está presente como dependência de **hibernate-core**, **hibernate-entitymanager**, **jasperreports**.

```xml
<exclusions>
	<exclusion>
		<groupId>dom4j</groupId>
		<artifactId>dom4j</artifactId>
	</exclusion>
</exclusions>
```

Exemplo da exclusão:

```xml
<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-core</artifactId>
	<version>4.0.0.Final</version>
	<scope>provided</scope>
	<exclusions>
		<exclusion>
			<groupId>dom4j</groupId>
			<artifactId>dom4j</artifactId>
		</exclusion>
	</exclusions>
</dependency>

<dependency>
	<groupId>org.hibernate</groupId>
	<artifactId>hibernate-entitymanager</artifactId>
	<version>4.0.0.Final</version>
	<scope>provided</scope>
	<exclusions>
		<exclusion>
			<groupId>dom4j</groupId>
			<artifactId>dom4j</artifactId>
		</exclusion>
	</exclusions>
</dependency>

<dependency>
	<groupId>net.sf.jasperreports</groupId>
	<artifactId>jasperreports</artifactId>
	<version>4.1.3</version>
	<exclusions>
		<exclusion>
			<groupId>dom4j</groupId>
			<artifactId>dom4j</artifactId>
		</exclusion>
	</exclusions>
</dependency>
```