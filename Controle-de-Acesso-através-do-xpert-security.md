- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Controle-de-Acesso-atrav%C3%A9s-do-xpert-security#introdu%C3%A7%C3%A3o)
- [Gerenciamento da Sessão a partir da classe SecuritySessionManager](https://github.com/xpert-framework/xpert-framework/wiki/Controle-de-Acesso-atrav%C3%A9s-do-xpert-security#gerenciamento-da-sess%C3%A3o-a-partir-da-classe-securitysessionmanager)
- [Bean para manter usuário e permissões na sessão](https://github.com/xpert-framework/xpert-framework/wiki/Controle-de-Acesso-atrav%C3%A9s-do-xpert-security#bean-para-manter-usu%C3%A1rio-e-permiss%C3%B5es-na-sess%C3%A3o)
- [Filtro para bloquear o acesso do usuário por página](https://github.com/xpert-framework/xpert-framework/wiki/Controle-de-Acesso-atrav%C3%A9s-do-xpert-security#filtro-para-bloquear-o-acesso-do-usu%C3%A1rio-por-p%C3%A1gina)
- [Bean para realizar login/logout do usuário na aplicação](https://github.com/xpert-framework/xpert-framework/wiki/Controle-de-Acesso-atrav%C3%A9s-do-xpert-security#bean-para-realizar-loginlogout-do-usu%C3%A1rio-na-aplica%C3%A7%C3%A3o)
- [Login utilizando SecurityLoginBean](https://github.com/xpert-framework/xpert-framework/wiki/Controle-de-Acesso-atrav%C3%A9s-do-xpert-security#login-utilizando-securityloginbean)
- [SecurityArea para verificação de acesso a nível de componente](https://github.com/xpert-framework/xpert-framework/wiki/Controle-de-Acesso-atrav%C3%A9s-do-xpert-security#securityarea-para-verifica%C3%A7%C3%A3o-de-acesso-a-n%C3%ADvel-de-componente)


## Introdução

Através desse módulo pode-se fazer o **controle de acesso** da aplicação. Este controle de acesso deve ser feito tanto a nível de urls, caso um usuário acesse uma url que não possua acesso ele deve ser redirecionado quanto a nível de componentes na tela, ou seja, uma dada funcionalidade só pode ser acessada para quem possuir sua permissão.

Dentro da suíte de componentes JSF também são disponibilizados componentes que fazem o controle de acesso a nível de componente (renderizar ou não um trecho da página).

Os artefatos que estão presentes no **xpert-security** estão listados abaixo:

Artefato | Descrição
---------|----------
AbstractUserSession | Guarda os dados da sessão do usuário. Pode ser um `@ManagedBean` de Sessão
AbstractSecurityFilter | Filtro para controle de usuário logado e de permissão por página
SecurityLoginBean | Bean que gerencia o login e logout no sistema
securityArea | Componente JSF para fazer controle de acesso a nível de componentes na tela



## Gerenciamento da Sessão a partir da classe SecuritySessionManager

A classe `SecuritySessionManager` (`com.xpert.security`) possui alguns métodos que ajudam no controle de sessão de usuário e permissões. Abaixo a lista dos principais métodos:

Método | Retorno | Descrição
-------|---------|---------
clearRoles() | void | Limpa as permissões da sessão atual.
putRoles(roles)	| void | Adiciona as permissões na sessão atual. O parâmetro de entrada é uma lista de do objeto `com.xpert.security.model.Role`.
hasURL(url) | boolean | Retorna _true_ se a sessão atual possui a url passada por parâmetro.
hasRole(key) | boolean | Retorna _true_ se a sessão atual possui alguma permissão com a chave passada por parâmetro. Várias chaves podem ser passadas separando por vírgula.
getRoles(request) | List<Role> | Retorna a lista de permissões da sessão atual.

## Bean para manter usuário e permissões na sessão

Um usuário logado na aplicação e suas permissões devem ser mantidos na sessão, para isso é disponibilizado a classe **AbstractUserSession** (`com.xpert.security.session`), através dela é possível definir esse dados de sessão. Esta classe pode ser utilizada em combinação com o SecurityFilter (próximo tópico) para fazer o controle de acesso a nível de URL.

Segue abaixo um exemplo de uma classe filha de `AbstractUserSession`:
 
```java
@ManagedBean
@SessionScoped
public class UserSessionMB extends AbstractUserSession implements Serializable {

    @EJB
    private RoleBO roleBO;
    private AdminUser user;
    private List<Role> roles;

    @Override
    public void createSession() {
        roles = roleBO.getRoles(user);
        super.createSession();
    }

    @Override
    public void setUser(User user) {
        this.user = (AdminUser) user;
    }

    @Override
    public AdminUser getUser() {
        return user;
    }

    @Override
    public List getRoles() {
        return roles;
    }
    
}
```

Detalhando a classe:

[[images/security-user-session.png]]

## Filtro para bloquear o acesso do usuário por página

Para fazer esse controle por página o xpert-framework disponibiliza o filtro `AbstractSecurityFilter` (pacote `com.xpert.security.filter`), essa classe é um facilitador para o controle de acesso a nível de páginas e de usuário logado na aplicação.

Exemplo de filtro para o controle de acesso:
 
```java
@WebFilter(filterName = "AdminFilter", urlPatterns = {"/view/*"})
public class AdminFilter extends AbstractSecurityFilter {

    @Override
    public String getUserSessionName() {
        return "userSessionMB";
    }

    @Override
    public String getHomePage() {
        return "/index.jsf";
    }

    @Override
    public String[] getIgnoredUrls() {
        return null;
    }

    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
    }

    @Override
    public void destroy() {
    }
}
```

Detalhando a classe:

[[images/security-filter.png]]

Esse filtro é uma implementação de `javax.servlet.Filter`, então configurações de onde deve agir o filtro são dadas através de sua especificação.

## Bean para realizar login/logout do usuário na aplicação

A classe **SecurityLoginBean** (`com.xpert.security.bean`) faz a abstração da lógica de login e logout do usuário. Ela disponibiliza métodos onde se define as configurações do login.

Exemplo de uma classe filha de **SecurityLoginBean**:

```java
@ManagedBean
public class LoginMB extends SecurityLoginBean {

    @EJB
    private DAO dao;
    @ManagedProperty(value = "#{userSessionMB}")
    private UserSessionMB userSessionMB;

    @Override
    public String getRedirectPageWhenSucess() {
        return "/view/home.jsf";
    }
    @Override
    public String getRedirectPageWhenLogout() {
        return "/index.jsf";
    }
    @Override
    public String getUserNotFoundMessage() {
        return "User not found";
    }

    @Override
    public String getInactiveUserMessage() {
        return "User inactive";
    }
    @Override
    public EntityManager getEntityManager() {
        return dao.getEntityManager();

    }
    @Override
    public boolean isLoginUpperCase() {
        return true;
    }
    @Override
    public boolean isValidateWhenNoRolesFound() {
        return true;
    }
    @Override
    public void onSucess(User user) {
    }
    @Override
    public Class getUserClass() {
        return User.class;
    }
    @Override
    public UserSessionMB getUserSession() {
        return getUserSessionMB();
    }
    public UserSessionMB getUserSessionMB() {
        return userSessionMB;
    }
    public void setSessaoUsuarioMB(UserSessionMB userSessionMB) {
        this.userSessionMB = userSessionMB;
    }   
}
```

Detalhando a classe:

[[images/security-login.png]]

Apesar de longa essa classe mostrada como exemplo exibe tudo que pode ser configurável no login do usuário, como por exemplo definir se o login deve ser UpperCase, ou ainda se deve ser validado quando  não se encontra permissões para esse usuário.

## Login utilizando SecurityLoginBean

Considerando a classe `LoginMB` (mostrada) acima a página para fazer esse login no sistema pode ser feito da seguinte maneira:

```xml
<h:form>
    <p:messages />            
    <h:panelGrid columns="2">

        <h:outputLabel for="user" value="User:"/>
        <p:inputText value="#{loginMB.userLogin}" required="true" requiredMessage="User is required"/>

        <h:outputLabel for="password" value="Password:"/>
        <p:password feedback="false"  value="#{loginMB.userPassword}" 
              required="true" maxlength="20" requiredMessage="Password is required"/>

    </h:panelGrid>
    
    <p:commandButton process="@form" update="@form" value="Login" action="#{loginMB.login}" />                            
</h:form>
```

Esse exemplo mostrado utiliza componentes primefaces, mas eles não são obrigatórios para isso.

## SecurityArea para verificação de acesso a nível de componente

Este componente está disponível através do namespace `xmlns:x="http://xpert.com/faces"` e recebe como parâmetro a chave de acesso (múltiplas chaves podem ser passadas separadas por vírgula) daquele trecho de código.
O exemplo baixo mostra um `p:commandButton` que só deve ser exibido para quem possua o acesso **person.delete**:

```xml
<x:securityArea rolesAllowed="person.delete">
   <p:commandButton process="@form" update="@form" action="#{personMB.delete}" />
</x:securityArea>
```

Abaixo o mesmo exemplo passando-se mais de uma chave:

```xml
<x:securityArea rolesAllowed="person.delete,person.create">
   <p:commandButton process="@form" update="@form" action="#{personMB.delete}" />
</x:securityArea>
```
 