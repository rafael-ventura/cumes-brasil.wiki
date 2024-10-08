# 🚀 Configuração Local para Desenvolvimento no Cumes Brasil

Siga este guia passo a passo 🛤️ para configurar seu ambiente de desenvolvimento e começar a trabalhar no projeto Cumes Brasil. Este processo inclui a instalação de ferramentas necessárias e a preparação do ambiente local.

## 🧰 Pré-requisitos

Antes de começar, certifique-se de ter as seguintes ferramentas instaladas:

- [ ] 🌐 **Git**: Para gerenciamento de versão e colaboração de código.
- [ ] 💻 **Node.js (+Npm)**: Para executar o ambiente de desenvolvimento do projeto.
- [ ] 📝 **VS Code** _(ou similares)_: Para editar e gerenciar o código-fonte.
- [ ] 🗄️ **SQLite**: Para gerenciar o banco de dados local.

## 📌 Passos para Configuração

1. **Baixar e Instalar Git** 🌐
    - Visite [Git](https://git-scm.com/downloads) e baixe a versão mais recente para o seu sistema operacional.
    - Siga as instruções de instalação.

2. **Baixar e Instalar Node.js e Npm** 💻
    - Acesse [Node.js](https://nodejs.org/en/download/) e baixe a versão recomendada.
    - Npm é instalado automaticamente com o Node.js.

3. **Baixar e Instalar um Editor de Código** 📝
    - Recomendamos o [VS Code](https://code.visualstudio.com/download), mas sinta-se à vontade para usar um editor de sua preferência.

4. **Clonar o Repositório do Projeto** 📂
    - Abra o terminal ou prompt de comando.
    - Execute `git clone [Link do Repositório]` para clonar o repositório do projeto.

5. **Instalar Dependências do Projeto** 🛠️
    - Navegue até a pasta raiz do projeto via terminal ou prompt de comando.
    - Execute `npm install` para instalar todas as dependências necessárias.

6. **Baixar e Configurar SQLite** 🗄️
    - Baixe o SQLite de [SQLite Download](https://www.sqlite.org/download.html).
    - Siga as instruções para configurá-lo em seu sistema.

7. **Preparar o Banco de Dados** 🏗️
    - Verifique se a pasta `\database\sqlite\` existe no projeto. Se não, crie-a.
    - Crie um arquivo chamado `cumes_brasil.db` dentro da pasta `\database\sqlite\` se ele ainda não existir.

8. **Executar o Script de Criação do Banco de Dados** 📜
    - No terminal, na pasta raiz do projeto, execute `npm run execute-ddl` para criar as tabelas e estruturas necessárias no banco de dados.

## 🔄 Processos Adicionais e Verificações

- [ ] **Configuração de Variáveis de Ambiente**: Verifique se todas as variáveis de ambiente necessárias estão configuradas.
- [ ] **Testar a Conexão com o Banco de Dados**: Garanta que sua aplicação está se conectando corretamente ao banco de dados SQLite.
- [ ] **Executar Testes Locais**: Rode `npm test` para executar testes locais e garantir que tudo está funcionando como esperado.

## 🎉 Conclusão

Agora você deve ter um ambiente de desenvolvimento totalmente configurado para o projeto Cumes Brasil. Explore o código, faça suas contribuições e ajude-nos a crescer! Qualquer dúvida ou problema, não hesite em entrar em contato com a equipe de desenvolvimento.

