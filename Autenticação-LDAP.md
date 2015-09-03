- [Introdução](https://github.com/xpert-framework/xpert-framework/wiki/Autentica%C3%A7%C3%A3o-LDAP#introdu%C3%A7%C3%A3o)
- [Usando a classe ActiveDirectory](https://github.com/xpert-framework/xpert-framework/wiki/Autentica%C3%A7%C3%A3o-LDAP#usando-a-classe-activedirectory)
- [Integração com o projeto gerado a partir do archetype](https://github.com/xpert-framework/xpert-framework/wiki/Autentica%C3%A7%C3%A3o-LDAP#integra%C3%A7%C3%A3o-com-o-projeto-gerado-a-partir-do-archetype)


## Introdução

A maior vantagem de se aproveitar uma autenticação **LDAP** (ou ActiveDirectory) é a possibilidade de que os usuários do sistema não terão outra senha e o sistema não irá gerenciar essas senhas.

Para conhecer mais sobre o LDAP segue alguns links:

- http://www.vivaolinux.com.br/artigo/Entendendo-o-LDAP
- http://www.gracion.com/server/whatldap.html
- http://stackoverflow.com/questions/663402/what-are-the-differences-between-ldap-and-active-directory

A partir da versão 1.8.1 do xpert-framework para lidar com a autenticação LDAP é possível usar a classe **ActiveDirectory** pacote `com.xpert.security`, que foi construída baseada nessa implementação.

## Usando a classe ActiveDirectory

Abaixo segue um exemplo para realizar a autenticação:

```java
public static void main(String[] args) {
     try {
            LdapContext context = ActiveDirectory.getConnection("usuario", "senha");
            context.close();
            System.out.println("Autenticação realizada com sucesso");
        } catch (AuthenticationException ex) {
            System.out.println("Autenticação não realizada");
        } catch (CommunicationException ex) {
            System.out.println("Falha ao se comunicar o com o servidor LDAP");
        } catch (NamingException ex) {
           System.out.println("Falha ao se comunicar o com o servidor LDAP");
        }
}
```

Para alterar a senha:

```java
LdapContext context = ActiveDirectory.getConnection(username, oldPass);
ActiveDirectory.getUser("usuario", "senha").changePassword("senha", "senhaNova", context);
context.close();
```

## Integração com o projeto gerado a partir do archetype

Para inserir a autenticação via LDAP em um projeto gerado a partir do archetype do xpert-framework, são necessárias as seguintes alterações:

**1** - Na classe `Usuario.java` criar um indicador para informar se o usuário se autentica via LDAP:

```java
private Boolean autenticacaoLdap;
 
//getters e setters
public Boolean getAutenticacaoLdap() {
        //para evitar null pointer, quando nulo retornar false
    if(autenticacaoLdap == null){
        return false;
    }
    return autenticacaoLdap;
}
 
public void setAutenticacaoLdap(Boolean autenticacaoLdap) {
    this.autenticacaoLdap = autenticacaoLdap;
}
```

Isso faz com que na nossa tabela usuario  seja criado esse campo `autenticacaoldap`, esses usuários terão um tratamento próprio em algumas partes do código.

**2** - Na classe `LoginMB.java` deve-se sobrescrever o método `authenticateUserPassword`, aqui será verificado se o usuário que está tentando logar possui autenticação LDAP, pois assim devemos chamar a classe ActiveDirectory para fazer a autenticação :

```java
@Override
public User authenticateUserPassword(User user, String password) {
    //se nao for LDAP
    if (((Usuario) user).getAutenticacaoLdap() == false) {
        return super.authenticateUserPassword(user, password);
    } else {
        try {
            LdapContext context = ActiveDirectory.getConnection(user.getUserLogin(), password);
            context.close();
            return user;
        } catch (AuthenticationException ex) {
            //erro de autenticacao retornar nulo, pois o usuario nao foi autenticado
            return null;
        } catch (CommunicationException ex) {
            logger.log(Level.SEVERE, "Erro na autenticacao Active Directory", ex);
            addErrorMessage("Erro ao se comunicar com o Servidor Active Directory. Entre em contato com o Administrador");
            return null;
        } catch (NamingException ex) {
            logger.log(Level.SEVERE, "Erro na autenticacao Active Directory", ex);
            addErrorMessage("Erro ao se comunicar com o Servidor Active Directory. Entre em contato com o Administrador");
            return null;
        }
    }
}
```

**3** - Inserir o campo autenticacaoLdap no formulário para cadastrar o usuário, para isso insera no `formCreateUsuario.xhtml` (esse arquivo fica em `{páginas web}/view/controleAcesso/usuario`) o seguinte conteúdo:

```xml
<div class="row">
    <div class="form-group col-lg-12 col-md-12 col-sm-6 col-xs-12">
        <div class="checkbox">
            <label>
                <h:selectBooleanCheckbox value="#{usuarioMB.entity.autenticacaoLdap}" />
                #{msg['usuario.autenticacaoLdap']}
            </label>
        </div>
    </div>
</div>
```

**4** - Na classe `UsuarioMB.java`, ao cadastrar um usuário um email é enviado para ele com um link para cadastro da senha, isso não vai ser necessário quando o atributo `autenticacaoLdap` estiver marcado no formulário, com isso o método `save()` dentro de UsuarioMB.java deve ficar assim:

```java
@Override
public void save() {
    boolean novo = getEntity().getId() == null;
    try {
        getBO().save(getEntity());
        //apos o cadastro feito tentar enviar senha do usuario
        if (novo && getEntity().getAutenticacaoLdap() == false) {
            try {
                usuarioBO.enviarSenhaCadastro(getEntity());
                FacesMessageUtils.info("solicitacaoRecuperacaoSenha.emailCadastroEnviado", getEntity().getEmail());
            } catch (BusinessException ex) {
                FacesMessageUtils.warning("solicitacaoRecuperacaoSenha.cadastroComSucessoSenhaNaoEnviada",
                        getEntity().getEmail(),
                        I18N.get(ex.getMessage(), ex.getParametros()));
            }
        }
        FacesMessageUtils.sucess();
    } catch (BusinessException ex) {
        FacesMessageUtils.error(ex);
    }
}
```

**5** - No projeto do archetype existe uma funcionalidade de "Esqueci a senha", onde o usuário informa o email dele e é enviado um email para que ele possa redefinir a senha, esse passo não poderá ser feito quando ele for LDAP, para evitar que esse email seja enviado, na classe `SolicitacaoRecuperacaoSenhaBO.java` no método  `save(email, tipoRecuperacaSenha)` deve-se colocar essa validação:

```java
if (usuario.getAutenticacaoLdap() == true) {
   throw new BusinessException("Este usuário possui autenticação via Active Directory/LDAP, para solicitar uma nova senha entre em contato com o Administrador de Redes");
}
```

Aqui essa mensagem pode ser customizada conforme as políticas de cada empresa

**6** - Na funcionalidade de alterar a senha, quando o usuário informar a nova senha, esta deve refletir no servidor LDAP, então algumas alterações devem ser feitas na classe `AlterPasswordBO.java`.

O método `validate()` ficará assim:

```java
public void validate(Usuario usuario, String password, String confirmPassword, String currentPassword, SolicitacaoRecuperacaoSenha solicitacaoRecuperacaoSenha) throws BusinessException {
    BusinessException exception = new BusinessException();
 
    //verificar se as senhas nao estao vazias
    if (Validation.isBlank(password)) {
        exception.add("required.senha");
    }
 
    if (Validation.isBlank(confirmPassword)) {
        exception.add("required.confirmacaoSenha");
    }
 
    if (solicitacaoRecuperacaoSenha == null) {
        if (Validation.isBlank(currentPassword)) {
            exception.add("required.senhaAtual");
        }
    }
 
    exception.check();
 
    if (!password.equals(confirmPassword)) {
        exception.add("business.senhaNaoConfere");
    }
 
    exception.check();
 
    //apenas para os q nao sao LDAP
    if (usuario.getAutenticacaoLdap() == false) {
        //verificar se a senha confere com a confirmacao. Caso uma solicitacao seja enviada, nao e necessario informar senha atual
        if (solicitacaoRecuperacaoSenha == null) {
            try {
 
                //verificar se a senha atual está correta
                if (!usuario.getUserPassword().equals(Encryption.getSHA256(currentPassword))) {
                    exception.add("business.senhaAtualNaoConfere");
                }
 
                exception.check();
            } catch (NoSuchAlgorithmException ex) {
                throw new RuntimeException(ex);
            }
 
            exception.check();
        }
    }
}
```

E o método save, ficará assim:

```java
public void save(Usuario usuario, String password, String confirmPassword, String currentPassword, SolicitacaoRecuperacaoSenha solicitacaoRecuperacaoSenha) throws BusinessException {
 
    validate(usuario, password, confirmPassword, currentPassword, solicitacaoRecuperacaoSenha);
 
    if (usuario.getAutenticacaoLdap() == false) {
        try {
            usuario.setUserPassword(Encryption.getSHA256(password));
        } catch (NoSuchAlgorithmException ex) {
            throw new RuntimeException(ex);
        }
 
        if (solicitacaoRecuperacaoSenha != null) {
            //novo usuario alterando a senha
            if (solicitacaoRecuperacaoSenha.getTipoRecuperacaoSenha() != null
                    && solicitacaoRecuperacaoSenha.getTipoRecuperacaoSenha().equals(TipoRecuperacaoSenha.NOVO_USUARIO)) {
                usuario.setSenhaCadastrada(true);
            }
            solicitacaoRecuperacaoSenha.setAtivo(false);
            solicitacaoRecuperacaoSenha.setDataAlteracaoSenha(new Date());
            solicitacaoRecuperacaoSenhaDAO.merge(solicitacaoRecuperacaoSenha);
        }
 
        usuarioDAO.merge(usuario);
    } else {
 
        try {
            //pegar conexao
            LdapContext conn = ActiveDirectory.getConnection(usuario.getUserLogin(), currentPassword);
            //alterar a senha
            ActiveDirectory.getUser(usuario.getUserLogin(), conn)
                    .changePassword(currentPassword, password, conn);
            conn.close();
        } catch (AuthenticationException ex) {
            throw new BusinessException("Senha Atual não Confere");
        } catch (InvalidAttributeValueException ex) {
            throw new BusinessException("A senha não atende os requisitos mínimos.");
        } catch (CommunicationException ex) {
            logger.log(Level.SEVERE, null, ex);
            throw new BusinessException("Erro ao alterar a senha via Active Directory");
        } catch (Exception ex) {
            logger.log(Level.SEVERE, null, ex);
            throw new BusinessException("Erro ao alterar a senha via Active Directory");
        }
 
    }
}
```
 