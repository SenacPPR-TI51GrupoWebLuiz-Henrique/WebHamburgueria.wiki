### Guia de Instalação

Este guia fornece as instruções necessárias para instalar e configurar o projeto **WebHamburgueria**.

### Pré-requisitos

- Visual Studio 2022 ou superior
- .NET Framework 4.8
- SQL Server 2019 ou Azure SQL
- Navegador atualizado (Chrome, Edge, Firefox, etc.)

### Passo a Passo de Instalação

1. Clone o repositório:
   ```bash
   git clone https://github.com/SenacPPR-TI51GrupoWebLuiz-Henrique/WebHamburgueria.git
   ```
2. Abra o projeto no Visual Studio.
3. Renomeie `ConnectionStrings-template.config` para `ConnectionStrings.config`.
4. Configure a string de conexão no arquivo `ConnectionStrings.config`.
5. Crie o banco de dados.
6. Execute o projeto (`F5` ou `Ctrl + F5`).

### Configuração

#### String de Conexão

No arquivo `ConnectionStrings.config`, seção `<connectionStrings>`, defina o nome do servidor, banco e credenciais.

### Uso e Funcionalidades

Para mais detalhes sobre as funcionalidades e como utilizá-las, consulte a seção [Uso e Funcionalidades](UsoFuncionalidades) da Wiki.