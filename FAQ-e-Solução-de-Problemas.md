### FAQ e Solução de Problemas

Esta página contém perguntas frequentes e soluções para problemas comuns relacionados ao projeto WebHamburgueria.

#### Perguntas Frequentes

**1. Como faço para configurar a string de conexão?**
- No arquivo `ConnectionStrings.config`, seção `<connectionStrings>`, defina o nome do servidor, banco e credenciais.

**2. Como crio um novo usuário?**
- Navegue até a tela de Usuários (`/Usuarios/Create`) e preencha as informações necessárias. Clique em "Salvar" para adicionar o novo usuário.

**3. Como acompanho os pedidos em tempo real?**
- Acesse a tela de Pedidos (`/Pedidos/Index`) para visualizar e gerenciar os pedidos em tempo real.

#### Solução de Problemas

**1. Erro de Conexão:**
- Verifique se a string de conexão está correta e o servidor de banco está ativo.

**2. Erro 404 ao acessar páginas:**
- Verifique se as rotas estão configuradas corretamente no `RouteConfig` (ou `MapControllerRoute` no .NET Core).

**3. Problemas de Layout:**
- Confirme se as referências ao CSS do Bootstrap e aos scripts estão corretas.