## What is Xpert-framework?

Xpert-Framework is a component suite for JSF 2, EJB and JPA/Hibernate, integrated with Primefaces, the main idea of xpert-framework is facilitate the development of Web applications.

## Dependencies

**Download**

Version | Release Date
--------|-------------
[xpert-framework 1.8.2](https://github.com/xpert-framework/download/raw/master/xpert-framework-1.8.2.jar) | 13/08/2015
[xpert-framework 1.8.1](https://github.com/xpert-framework/download/raw/master/xpert-framework-1.8.1.jar) | 08/05/2015
[xpert-framework 1.8](https://github.com/xpert-framework/download/raw/master/xpert-framework-1.8.jar) | 28/10/2014
[xpert-framework 1.7.1](https://github.com/xpert-framework/download/raw/master/xpert-framework-1.7.1.jar) | 28/08/2014
[xpert-framework 1.7](https://github.com/xpert-framework/download/raw/master/xpert-framework-1.7.jar) | 10/06/2014

**Maven**

Add this dependency to your `pom.xml`.
```xml
<dependency>
    <groupId>com.xpert</groupId>
    <artifactId>xpert-framework</artifactId>
    <version>1.8.2</version>
</dependency>
```
<sub>_* Xpert-framework is not in maven central, so you need to manually install_</sub>

**Archetypes**

Archetype | Zip | Jar | Release Date
----------|-----|----|-----------|
war-archetype-1.3 | [xpert-framework-war-archetype-1.3.zip](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.3/xpert-framework-war-archetype-1.3.zip) | [xpert-framework-war-archetype-1.3.jar](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.3/xpert-framework-war-archetype-1.3.jar) | 13/08/2015
ear-archetype-1.3 | [xpert-framework-ear-archetype-1.3.zip](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.3/xpert-framework-ear-archetype-1.3.zip) | [xpert-framework-ear-archetype-1.3.jar](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.3/xpert-framework-ear-archetype-1.3.jar) | 13/08/2015
war-archetype-1.2 | [xpert-framework-war-archetype-1.2.zip](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.2/xpert-framework-war-archetype-1.2.zip) | [xpert-framework-war-archetype-1.2.jar](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.2/xpert-framework-war-archetype-1.2.jar) | 08/05/2015
ear-archetype-1.2 | [xpert-framework-ear-archetype-1.2.zip](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.2/xpert-framework-ear-archetype-1.2.zip) | [xpert-framework-ear-archetype-1.2.jar](https://github.com/xpert-framework/download/raw/master/archetypes/archetypes-1.2/xpert-framework-ear-archetype-1.2.jar) | 08/05/2015



## O que é o xpert-framework?

O **xpert-framework** surgiu com o objetivo de facilitar o desenvolvimento com **JavaEE**. Ao longo da experiência prática de desenvolvimento de projetos grandes surgiram problemas e a necessidade de alguns incrementos que a especificação do JavaEE e suas implementações não fornecem.

Além de JavaEE, o xpert-framework é fortemente ligado ao framework **hibernate** e ao **primefaces**, por isso ele também provê utilitários nessas tecnologias.

## Demo

http://showcase.xpertsistemas.com.br/

## Documentação em Português

Versão PDF: 

- [xpert-framework-1.8.1](https://github.com/xpert-framework/download/raw/master/docs/xpert_framework_1_8_1.pdf)
- [xpert-framework-1.8](https://github.com/xpert-framework/download/raw/master/docs/xpert_framework_1_8.pdf)
- [xpert-framework-1.7](https://github.com/xpert-framework/download/raw/master/docs/xpert_framework_1_7.pdf)
- [xpert-framework-1.6](https://github.com/xpert-framework/download/raw/master/docs/xpert_framework_1_6.pdf)
- [xpert-framework-1.5](https://github.com/xpert-framework/download/raw/master/docs/xpert_framework_1_5.pdf)
- [xpert-framework-1.4](https://github.com/xpert-framework/download/raw/master/docs/xpert_framework_1_4.pdf)
- [xpert-framework-1.3](https://github.com/xpert-framework/download/raw/master/docs/xpert_framework_1_3.pdf)

Versão web:

- [Dependências](https://github.com/xpert-framework/xpert-framework/wiki/Depend%C3%AAncias)
- [Configurando o arquivo **xpert-config.xml**](https://github.com/xpert-framework/xpert-framework/wiki/Arquivo-xpert-config.xml)
- [Classes Utilitárias](https://github.com/xpert-framework/xpert-framework/wiki/Utilit%C3%A1rios)
- [Xpert-Faces](https://github.com/xpert-framework/xpert-framework/wiki/xpert-faces)
 - [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/xpert-faces#introducao)
 - [Conversores](https://github.com/xpert-framework/xpert-framework/wiki/Conversores)
    - [Entity Converter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#entity-converter)
    - [Entity Converter List](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#entity-converter-list)
    - [CPF Converter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#cpf-converter)
    - [CNPJ Converter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#cnpj-converter)
    - [YesNoConverter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#yesnoconverter)
    - [ActiveInactiveConverter](https://github.com/xpert-framework/xpert-framework/wiki/Conversores#activeinactiveconverter)
 - [Componentes JSF](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF)
    - [BooleanSelectItens](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#booleanselectitens)
    - [Confirmation](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#confirmation)
    - [CPF e CNPJ](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#cpf-e-cnpj)
    - [DataTableActions](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#datatableactions)
    - [DataTableExporter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#datatableexporter)
    - [Download](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#download)
    - [FilterOnEnter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#filter-on-enter)
    - [Find All Bean](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#find-all-bean)
    - [Group](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#group)
    - [Initializer](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#initializer)
    - [InputNumber](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#input-number)
    - [Legends](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#legends)
    - [Mask](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#mask)
    - [Modal Messages](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#modal-messages)
    - [PDFPrinter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#pdfprinter)
    - [RestorableFilter](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#restorablefilter)
    - [Spread Checkbox/Radio](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#spread-checkboxradio)
    - [Sum, Avg, Min e Max](https://github.com/xpert-framework/xpert-framework/wiki/Componentes-JSF#sum-avg-min-e-max)
- [I18N do Bean validation](https://github.com/xpert-framework/xpert-framework/wiki/i18n-do-BeanValidation)
- [Tratamento de Regra de Negócio com o **BusinessException**](https://github.com/xpert-framework/xpert-framework/wiki/Tratamento-de-Regra-de-Neg%C3%B3cio-com-o-Business-Exception)
- [Exibindo mensagem com o **FacesMessageUtils**](https://github.com/xpert-framework/xpert-framework/wiki/Exibindo-mensagem-com-o-FacesMessageUtils)
- [Restrictions](https://github.com/xpert-framework/xpert-framework/wiki/Restrictions)
- [Consultas dinâmicas com o **QueryBuilder**](https://github.com/xpert-framework/xpert-framework/wiki/Consultas-din%C3%A2micas-com-o-QueryBuilder)
- [DAO Genérico - **BaseDAO**](https://github.com/xpert-framework/xpert-framework/wiki/DAO-Gen%C3%A9rico---BaseDAO)
- [DataTable paginado no banco com o **LazyDataModelImpl**](https://github.com/xpert-framework/xpert-framework/wiki/DataTable-paginado-no-banco-com-o-LazyDataModelImpl)
- [Definindo os joins com o **JoinBuilder**](https://github.com/xpert-framework/xpert-framework/wiki/Definindo-os-joins-com-o-JoinBuilder)
- [Unicidade dos campos com **UniqueField**](https://github.com/xpert-framework/xpert-framework/wiki/Unicidade-dos-campos-com-UniqueField)
- [Criação de relatórios com o **FacesJasper**](https://github.com/xpert-framework/xpert-framework/wiki/Cria%C3%A7%C3%A3o-de-relat%C3%B3rios-com-o-FacesJasper)
- [Artefatos padronizados para CRUDs](https://github.com/xpert-framework/xpert-framework/wiki/Artefatos-padronizados-para-CRUDs)