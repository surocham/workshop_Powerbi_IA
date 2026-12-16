---
created: 2026-12-15
status: v1
tags:
  - workshop
  - jornada-de-dados
  - instalacao
source:
  - "[[Material de apoio - Dia 1]]"
  - "https://learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp"
  - "https://code.claude.com/docs/en/setup"
  - "https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli"
---
# Guia de instalação: Power BI com Claude Code e GitHub Copilot

Este guia prepara o seu computador para o workshop. Faça **antes** da aula: instalação ao vivo come o tempo de prática.

> **Sistema:** Windows 10 (versão 1809 ou mais nova) ou Windows 11. O Power BI Desktop e o MCP de modelagem não rodam no macOS.

## Resumo: o que instalar

| # | Ferramenta | Obrigatório? | Quando |
|---|---|---|---|
| 1 | Power BI Desktop | Sim | Antes do Dia 1 |
| 2 | VS Code | Sim | Antes do Dia 1 |
| 3 | Git + conta no GitHub | Sim | Antes do Dia 1 |
| 4 | Node.js | Sim (para o MCP e para o Copilot CLI) | Antes do Dia 1 |
| 5 | **Uma** ferramenta de IA: Claude Code **ou** GitHub Copilot | Sim, pelo menos uma | Antes do Dia 1 |
| 6 | MCP de modelagem do Power BI | Sim | **Entre o Dia 1 e o Dia 2** |

### Como instalar mais rápido: o `winget`

O Windows tem um instalador de programas pela linha de comando, o **winget**. Quase tudo deste guia pode ser instalado com ele. Para usar:

1. Clique com o botão direito no menu Iniciar e abra o **Terminal** (ou o **PowerShell**).
2. Cole o comando e tecle Enter.
3. **Feche e abra o terminal de novo** depois de cada instalação, para ele reconhecer o programa novo.

Se preferir, cada seção também tem o link para baixar o instalador do jeito tradicional.

---

## 1. Power BI Desktop

**Recomendado: pela Microsoft Store.** Ele se atualiza sozinho todo mês.

- Abra a **Microsoft Store**, procure **Power BI Desktop** e clique em **Instalar**.

### Configurar para salvar em PBIP

1. Abra o Power BI Desktop.
2. **Arquivo → Opções e configurações → Opções → Recursos de visualização**.
3. Se aparecerem na lista, marque:
   - Opção de salvar projeto do Power BI (.pbip)
   - Armazenar modelo semântico usando o formato TMDL
   - Armazenar relatórios usando o formato de metadados aprimorado (PBIR)
4. Clique em **OK** e **reinicie** o Power BI Desktop.

Se essas opções não aparecerem, é porque na sua versão elas já vêm ligadas.

### Desligar a data/hora automática

Ainda em **Opções**:

- **Global → Carregamento de dados → Inteligência de tempo:** desmarque **Data/hora automática para novos arquivos**.

Assim o Desktop não cria tabelas de data escondidas para cada coluna de data.

---

## 2. VS Code

```powershell
winget install Microsoft.VisualStudioCode
```

Ou baixe em **code.visualstudio.com**.

Durante a instalação, marque **"Adicionar ao PATH"** e **"Adicionar a ação Abrir com Code"** no menu de contexto. Assim você abre qualquer pasta no VS Code com o botão direito.

---

## 3. Git e GitHub

### Instalar o Git

```powershell
winget install --id Git.Git -e
```

Ou baixe em **git-scm.com/downloads/win**. Pode aceitar as opções padrão do instalador.

### Configurar o seu nome e e-mail

Feche e abra o terminal e rode, com os **seus** dados:

```powershell
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
```

É o nome que vai aparecer em cada commit.

### Criar a conta no GitHub

1. Acesse **github.com** e clique em **Sign up**.
2. Use, de preferência, o mesmo e-mail que você configurou no Git.

### Conectar o VS Code ao GitHub

1. Abra o VS Code.
2. Clique no ícone de **conta** (canto inferior esquerdo) → **Entrar com o GitHub**.
3. Autorize no navegador.

### Opcional: GitHub CLI

O GitHub CLI (`gh`) deixa o agente de IA criar repositórios e abrir pull requests por você.

```powershell
winget install GitHub.cli
gh auth login
```

---

## 4. Node.js

O Node.js é usado para rodar o **MCP de modelagem do Power BI** e para instalar o **Copilot CLI**.

```powershell
winget install OpenJS.NodeJS.LTS
```

Ou baixe a versão **LTS** em **nodejs.org**.

Feche e abra o terminal e confira:

```powershell
node --version
```

Precisa mostrar **v22** ou mais nova.

---

## 5. A ferramenta de IA

Você precisa de **pelo menos uma**. Se tiver as duas, ótimo: o workshop mostra onde cada uma muda.

|                      | Claude Code                                                                                                    | GitHub Copilot                   |
| -------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| **Empresa**          | Anthropic                                                                                                      | Microsoft                        |
| **Plano necessário** | Claude Pro, Max, Team ou Enterprise, ou conta da Claude Console. **O plano gratuito não inclui o Claude Code** | Uma assinatura do GitHub Copilot |
| **No VS Code**       | Extensão **Claude Code**                                                                                       | Chat do **GitHub Copilot**       |
| **No terminal**      | Comando `claude`                                                                                               | Comando `copilot`                |

### 5A. Claude Code

#### No terminal (CLI)

Abra o **PowerShell** e rode o instalador oficial:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Alternativas:

```powershell
winget install Anthropic.ClaudeCode
```

```powershell
npm install -g @anthropic-ai/claude-code@latest
```

O instalador oficial se atualiza sozinho. Pelo winget, atualize de vez em quando com `winget upgrade Anthropic.ClaudeCode`.

Feche e abra o terminal, e confira:

```powershell
claude --version
```

**Primeiro login:**

```powershell
claude
```

O navegador abre. Entre com a sua conta do Claude e autorize. Para conferir se está tudo certo, rode `claude doctor`.

#### No VS Code

1. Abra o VS Code → aba **Extensions** (`Ctrl+Shift+X`).
2. Procure **Claude Code** (da Anthropic) e clique em **Install**.
3. Clique no ícone laranja do Claude, no canto superior direito do editor.
4. Entre com **Claude.ai subscription**.

A extensão e o terminal usam o mesmo login: entrou em um, entrou no outro.

### 5B. GitHub Copilot

#### No VS Code

1. Abra o VS Code e entre com a sua conta do GitHub (passo 3).
2. Abra o chat do Copilot: ícone do Copilot no topo da janela, ou `Ctrl+Alt+I`.
3. Se o VS Code pedir, instale a extensão **GitHub Copilot Chat**.
4. No seletor do chat, escolha o modo **Agent**. É nele que o Copilot edita arquivos e usa o MCP.

#### No terminal (Copilot CLI)

```powershell
winget install GitHub.Copilot
```

Ou, com o Node.js 22 ou mais novo:

```powershell
npm install -g @github/copilot
```

Feche e abra o terminal e rode:

```powershell
copilot
```

Na primeira vez, digite `/login` e siga as instruções na tela.

> Se você usa o Copilot pela empresa, o administrador da organização precisa ter liberado o Copilot CLI e o uso de servidores MCP.

---

## 6. MCP de modelagem do Power BI

**Tarefa de casa entre o Dia 1 e o Dia 2.**

O MCP é o "cabo" entre a IA e o modelo **aberto** no Power BI Desktop. A Microsoft publica o servidor oficial, chamado **Power BI Authoring MCP server** (o pacote se chama `@microsoft/powerbi-modeling-mcp`). Ele roda no seu computador e conversa com o Power BI Desktop.

Instale **na ferramenta que você vai usar**. Se usar as duas, instale nas duas.

### 6A. No Claude Code

No terminal, rode **uma vez**:

```powershell
claude mcp add --transport stdio --scope user powerbi-modeling -- cmd /c npx -y @microsoft/powerbi-modeling-mcp@latest --start --accepteula
```

- `--scope user`: o MCP fica disponível em todos os seus projetos.
- `cmd /c`: no Windows, o `npx` precisa ser chamado por meio do `cmd`.

Confira:

```powershell
claude mcp list
```

O `powerbi-modeling` tem que aparecer como conectado. A extensão do Claude Code no VS Code usa essa mesma configuração.

### 6B. No GitHub Copilot do VS Code

1. Abra o VS Code → aba **Extensions** (`Ctrl+Shift+X`).
2. Procure **Power BI Modeling MCP** (da Microsoft, publicada como *analysis-services*) e clique em **Install**.
3. Abra a **Command Palette** (`Ctrl+Shift+P`), rode **MCP: List Servers** e confira se o servidor do Power BI aparece na lista.
4. No chat do Copilot, em modo **Agent**, clique no ícone de **ferramentas** e confira se as ferramentas do Power BI estão marcadas.

### 6C. No Copilot CLI

```powershell
copilot mcp add powerbi-modeling -- npx -y @microsoft/powerbi-modeling-mcp@latest --start
```

Confira:

```powershell
copilot mcp get powerbi-modeling
```

### Testar a conexão

1. Abra o projeto do Golden Labs (`.pbip`) no **Power BI Desktop** e deixe aberto.
2. Abra a pasta do projeto no VS Code e abra o chat da sua ferramenta (no Copilot, em modo **Agent**).
3. Peça:

```
Conecte no arquivo do Golden Labs aberto no Power BI Desktop e liste as tabelas do modelo.
```

4. A ferramenta vai pedir permissão para usar o MCP. Autorize.
5. Se a resposta listar `f_atendimento`, `d_paciente`, `d_unidade` e as outras tabelas, **está pronto para o Dia 2**.

### Cuidados com o MCP

- **Instale só o servidor local.** A Microsoft também tem uma versão hospedada (para modelos publicados no Fabric), mas ela não enxerga o Power BI Desktop. Com as duas registradas, a IA fica confusa sobre qual usar.
- **Não instale ainda o plugin `powerbi-authoring`** da Microsoft. Ele traz skills próprias, que vão se misturar com as skills do Golden Labs que construímos no workshop. Vale testar depois.
- **Trabalhe sempre com o projeto no Git.** O MCP altera o modelo de verdade. O Git é o que permite revisar e voltar atrás.
- **Cuidado com o que vai para a IA.** O que o MCP lê do modelo (metadados e resultados de consulta) vai para o provedor da IA. No projeto real, consulte só dado agregado.

---

## Checklist final

Rode no terminal e confira cada linha:

```powershell
git --version
node --version
code --version
claude --version     # se usar Claude Code
copilot --version    # se usar o Copilot CLI
```

- [x] Power BI Desktop instalado, com PBIP/TMDL/PBIR ligados
- [x] VS Code instalado e conectado ao GitHub
- [x] Git instalado, com nome e e-mail configurados
- [x] Conta no GitHub criada
- [x] Node.js v22 ou mais novo
- [x] Claude Code **ou** GitHub Copilot funcionando no VS Code
- [ ] **Antes do Dia 2:** MCP de modelagem instalado e o teste de conexão listando as tabelas

## Problemas comuns

| Problema | O que fazer |
|---|---|
| "comando não reconhecido" depois de instalar | Feche e abra o terminal. Se continuar, reinicie o computador |
| O `winget` não existe | Atualize o **Instalador de Aplicativo** pela Microsoft Store, ou use os links de download |
| O Claude Code pede plano pago | O plano gratuito do Claude não inclui o Claude Code. Use Pro ou superior, ou o GitHub Copilot |
| O MCP aparece como desconectado no Claude Code | Confira o Node.js (`node --version`). Remova e adicione de novo: `claude mcp remove powerbi-modeling` e repita o comando do passo 6A |
| As ferramentas do MCP não aparecem no Copilot | Confira se o chat está em modo **Agent**. Em conta de empresa, o administrador precisa liberar **MCP servers in Copilot** |
| A IA não encontra o modelo | O arquivo precisa estar **aberto** no Power BI Desktop antes do pedido |

## Links oficiais

- Power BI Authoring MCP server: learn.microsoft.com/power-bi/developer/mcp/power-bi-authoring-mcp
- Repositório do MCP (problemas e opções): github.com/microsoft/powerbi-modeling-mcp
- Claude Code: code.claude.com/docs/en/setup
- Copilot CLI: docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli
- MCP no VS Code: code.visualstudio.com/docs/copilot/customization/mcp-servers
