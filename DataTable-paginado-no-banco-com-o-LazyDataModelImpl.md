Para criar um `LazyDataModel` (Primefaces) com paginação real no banco de dados, o xpert-framework disponibiliza a classe LazyDataModelImpl (com.xpert.faces.primefaces).
Esta classe recebe como parâmetro o DAO da entidade a ser consultada.
15.1. Utilização Básica
A utilização básica, basta passar a ordenação e o DAO.
Exemplo - Recuperar ofertas ordenadas por data de cadastro (da maior para menor):
LazyDataModel ofertas = new LazyDataModelImpl<Oferta>("dataCadastro DESC", ofertaDAO);

15.2. Adicionar restrições na consulta do LazyDataModel
Para consultas mais complexas, pode-se utilizar Restrictions para filtrar a consulta.
Exemplo - O método abaixo retorna as ofertas de um determinado site, que contenha uma determinada descrição, ordendos por descrição.

    public LazyDataModel<Oferta> getOfertas(Site site, String descricao) {
       
        Restrictions restrictions = new Restrictions();
        restrictions.add("site", site);
        restrictions.add("descricao", RestrictionType.LIKE, descricao);
        
        return new LazyDataModelImpl<Oferta>("descricao", restrictions, ofertaDAO);
    }
Mais informações sobre essas restrições podem ser encontradas na sessão Restriction e Restrictions.
15.3. Filtros da coluna
O LazyDataModelImpl faz a filtragem no banco a partir do campo definido no atributo “filterBy” definido no componente “column”. Para isso ele utiliza o tipo de restrição RestrictionType.DATA_TABLE_FILTER seguindo a seguinte regra:
Tipo de Campo	Descrição
String	Utiliza consulta “like” (que contenha a String seja no inicio, meio ou fim).
Long, Integer, BigDecimal	Utiliza consulta “igual a”
Boolean	Utiliza consulta “igual a”. Para evitar que tenha que ser digitado “true” ou “false” pode ser utilizado o filterOptions com o “booleanSelectItensEmptyOptions”. Exemplo: filterOptions="#{booleanSelectItensEmptyOption}".
Date e Calendar	Tenta consultar pela data convertida em String, a data deve seguir o padrão java “SimpleDateFormat.MEDIUM” do Locale Atual. E caso sejam passados 2 valores separados por hífen “-” é feita uma consulta de intervalos e as 2 datas. Exemplo(pt_BR): “01/01/13 - 01/02/13” traria os registros entre essas 2 datas. O uso do componente DateFilter facilita essa filtragem.
 
15.4. Recuperar todos os registros de maneira não pagina
O LazyDataModelImpl, realiza a consulta por demanda, pois o dataTable do primefaces chama o método load() sempre que o dataTable é chamado.
Existem casos onde é necessário exibir na tela paginado, mas em um dado momento essa lista precisa ser recuperada por completo, para isso existe o método getAllResults().
Supondo o seguinte dataModel para cidades:
LazyDataModelImpl<Cidade> cidadesLazy = new LazyDataModelImpl<Cidade>("descricao", cidadeDAO);
Para recuperar todos os registros (serão filtrados conforme os filtros do dataTable):
List<Cidade> cidades = cidadesLazy.getAllResults();

15.5. Manipulando a Ordenação com o OrderByHandler

Ao definir o sortBy no componente p:column podemos definir a ordenação da coluna com um atributo específico do objeto. Para manipular essa ordenação podemos setar o OrderByHandler no LazyDataModelImpl. 
Como o OrderByHandler é uma interface, devemos instanciá-lo sobrescrevendo o método getOrderBy(String orderBy), que retorna String, o código da interface é descrito abaixo:
public interface OrderByHandler {
    
    public String getOrderBy(String orderBy);
    
}
Para definir o OrderByHandler pode utilizar o método setOrderByHandler:
dataModel.setOrderByHandler(orderByHandler);
Exemplo de Utilização
O exemplo a seguir, quando a ordenação for “code”, a ordenação será manipulada para que fique “ORDER BY code, year ”:
Código da coluna no data table:
<p:column headerText="Código" sortBy="#{ produto.codigo}" >
	<h:outputText value="#{produto.codigo}" />
</p:column>
Definindo o OrderByHandler para o LazyDataModel:




LazyDataModelImpl<Produto> produtos = new LazyDataModelImpl< Produto >("nome", produtoDAO);

//criando o handler
OrderByHandler orderByHandler = new OrderByHandler() {
	@Override
	public String getOrderBy(String orderBy) {
		if (orderBy != null && orderBy.equals("codigo")) {
			return "codigo, year";
		}
		return orderBy;
	}
};
//setando o handler no dataModel
produtos.setOrderByHandler(orderByHandler);
Dessa forma é possível tratar as mais diversas ordenações, e para cada campo fazer uma maneira personalizada.
Utilização no AbstractBaseBean
Para definir o OrderByHandler em um AbstractBaseBean podemos sobrescrever o método getOrderByHandler(), como mostrado abaixo:
@Override
public OrderByHandler getOrderByHandler() {
	return orderByHandler;
}
15.6. Manipulando as restrições com o FilterByHandler
Ao definir o filterBy no componente p:column podemos definir o filtro da coluna com um atributo específico do objeto. Para manipular esse filtro, podemos definir um FilterByHandler no LazyDataModel.
Como o FilterByHandler é uma interface, devemos instanciá-lo sobrescrevendo o método getFilterBy(String property, Object value), que retorna o tipo Restrictions (lista de restrições a ser aplicada na consulta),o código da interface é descrito abaixo:
public interface FilterByHandler {
    
    public Restrictions getFilterBy(String property, Object value);
    
}
Para definir o FilterByHandler pode utilizar o método setFilterByHandler:
dataModel.setFilterByHandler(filterByHandler);
Exemplo de Utilização
Considere o seguinte cenário, a classe Atividade.java e nela temos o campo dataPrevista, para saber se a atividade está atrasado devemos comparar a data prevista  com a data atual.
Atraso = dataPrevista < dataAtual
Classe Atividade.java:
@Entity
public class Atividade{
    
	@Id
	private Long id;
	@Temporal(TemporalType.DATE)
	private Data dataPrevista;
	@Transient
	private boolean apenasAtrasadas;
	
	public boolean isAtrasado() {
                 if (dataPrevista != null) {
                     return new Date().after(dataPrevista);
                 }
                 return false;
            }
	
          //getters and setters
}
•	O método isAtrasado retorna true se a data atual for maior que a data prevista.
•	O atributo apenasAtrasadas vai servir para manipular a consulta do handler.
Coluna com o campo “atrasado”:
<p:column headerText="Atrasada?" filterBy="#{atividade.apenasAtrasadas}"
		  filterOptions="#{booleanSelectItensEmptyOption}" >
	<h:outputText value="#{atividade.atrasado}" converter="yesNoConverter"/>
</p:column>
Criando um método para retornar o handler:
public FilterByHandler getFilterByHandler() {

        FilterByHandler filterByHandler = new FilterByHandler() {
	 @Override
	 public Restrictions getFilterBy(String property, Object value) {
			
	        if (property.equals("apenasAtrasados") && value != null && !value.toString().isEmpty()) {
		boolean atrasada = Boolean.valueOf(value.toString());
		Restrictions restrictions = new Restrictions();
		if (atrasada == true) {
		      //que data prevista seja menor que a data atual
		      restrictions.lessThan("dataPrevista", new Date(), TemporalType.DATE);
		} else {
		      //que data prevista seja maior ou igual a data atual
		     restrictions.greaterEqualsThan("dataPrevista", new Date(), TemporalType.DATE);
		}
		return restrictions;
	          }
	         return null;
	}
        };

       return filterByHandler;
}
Definindo o handler em uma instância do data model:
//criando o LazyDataModel
LazyDataModelImpl<Atividade> atividades = new LazyDataModelImpl<Atividade>("id", atividadeDAO);
//setando o handler
atividades.setFilterByHandler(getFilterByHandler());
Utilização no AbstractBaseBean
Para definir o FilterByHandler em um AbstractBaseBean podemos sobrescrever o método getFilterByHandler(), como mostrado abaixo:
@Override
public FilterByHandler getFilterByHandler() {
	return filterByHandler;
}
15.7. Definir se os dados serão ou não carregados
Caso exista alguma regra de negócio para definir se os dados serão ou não exibidos, podemos usar o método setLoadData(boolean loadData).
Exemplo de Utilização
LazyDataModelImpl<Atividade> atividades = new LazyDataModelImpl<Atividade>("id", atividadeDAO);
atividades.setLoadData(false);
15.8. Definindo quando realizar o count com o LazyCountType
Por padrão um LazyDataModel faz um count para saber quantos registros existem no banco de dados. Dessa maneira é possível calcular a quantidade de páginas e quantidade total de registros.
Existem três tipos para ele, e são definidos através da enum LazyCountType, os possíveis valores são:
Tipo de Count	Descrição
LazyCountType. ALWAYS	Valor padrão. Sempre faz o count, ou seja, o count inicial, ao paginar e ao se filtrar.
LazyCountType.NONE	Nunca realiza o count. Útil para grandes quantidades de registros, onde realizar um count, pode ser muito custoso.
LazyCountType.ONLY_ONCE	Realiza o count apenas quando a construir a tabela e quando acontecem mudança nos filtros de consulta.
Quando não definido tipo o padrão assumido é o LazyCountType .ALWAYS.
Ao se definir NONE, é necessário ter em mente que não é possível definir a quantidade de páginas que a tabela vai gerar, sendo assim é assumido o valor Integer.MAX_VALUE.
Exemplo de Utilização
LazyDataModelImpl<Atividade> atividades = new LazyDataModelImpl<Atividade>("id", atividadeDAO);
atividades.setLazyCountType (LazyCountType.ONLY_ONCE);
