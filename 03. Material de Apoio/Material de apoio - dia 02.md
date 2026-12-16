---
created: 2026-12-16
status: v1
tags:
  - workshop
  - jornada-de-dados
  - material-de-apoio
source:
  - "[[Material de apoio - Dia 1]]"
  - "[[Workshop 15-16-12 - Outline 4h]]"
  - "[[Guia de instalação]]"
---
# Power BI com Claude Code e GitHub Copilot: material de apoio do Dia 2

## Como usar este material

Siga na ordem, porque cada seção usa o que a anterior deixou pronto. Os blocos **Faça você** são os exercícios, e os prompts estão em blocos de código para copiar sem mudar. Travou? Volte ao último commit.

### O caminho do Dia 2

| # | Etapa | Você sai com |
|---|---|---|
| 1 | O MCP | A IA conectada ao modelo aberto no Desktop, e o mapa do Fabric IQ para depois |
| 2 | Medidas DAX | A tabela `_Medidas`, as colunas calculadas e as medidas base, conferidas |
| 3 | Visuais em PBIR | A página Visão Geral montada pela IA |
| 4 | Tema | O relatório com a identidade visual do Golden Labs |
| 5 | Dever de casa | Auditoria de boas práticas e documentação geradas por skill |

---

## 1. O MCP: um servidor para construir, outro para perguntar

Até aqui, a IA trabalhou de um jeito só: lendo e escrevendo os arquivos do PBIP com o Power BI Desktop fechado. Funciona bem para modelagem e para a calendário, mas tem um limite sério quando o assunto é DAX: **a IA escreve a medida sem conseguir rodá-la.** Ela não sabe se a fórmula tem erro nem se o número bate.

O **MCP** (Model Context Protocol) resolve isso. É um padrão aberto que define como uma ferramenta de IA conversa com sistemas externos, como um cabo USB entre a IA e o Power BI. São três papéis: o **host** é o programa onde você trabalha (o VS Code), o **cliente** é a IA dentro dele (o Copilot ou o Claude Code), e o **servidor** é quem expõe as ferramentas (o Power BI).

A Microsoft tem dois servidores MCP para Power BI, e a escolha depende de uma pergunta só: **a IA vai construir o modelo ou vai usar o modelo?**

| Você quer… | Use |
|---|---|
| Criar ou mudar tabelas, medidas, relacionamentos, grupos de cálculo | **Power BI Authoring MCP** |
| Aplicar boas práticas, refatorar DAX, documentar o modelo | **Power BI Authoring MCP** |
| Trabalhar no Power BI Desktop ou nos arquivos PBIP do Git | **Power BI Authoring MCP**, versão local |
| Responder perguntas de negócio sobre dados do Power BI, em português | **Fabric IQ MCP** |
| Dar dados do Power BI para o Microsoft 365 Copilot, o Copilot Studio ou um agente próprio | **Fabric IQ MCP** |

Os dois se completam. O caminho que a própria Microsoft recomenda é usar o Authoring para construir e documentar o modelo, e depois o Fabric IQ para que todo mundo possa fazer perguntas a ele. É exatamente o caminho do Golden Labs: hoje a Mariana constrói, e amanhã a diretoria pergunta.

### Hoje: o Authoring MCP, no seu computador

Na aula, usamos o **Authoring MCP na versão local**. Ele roda no seu computador, conecta no modelo aberto no Power BI Desktop e deixa a IA criar medidas e, principalmente, **rodar consultas DAX e ver o resultado** antes de entregar. A instalação ficou de tarefa de casa ([[Guia de instalação]], passo 6). Para testar, abra o `Golden_labs.pbip` no Desktop e peça (no Copilot, em modo **Agent**):

```
Conecte no arquivo do Golden Labs aberto no Power BI Desktop e liste as tabelas do modelo.
```

Duas coisas mudam em relação ao Dia 1. O Desktop agora fica **aberto**, e os arquivos TMDL só mudam quando **você salva** (Ctrl+S): a IA escreve no modelo que está na memória do Desktop, e até você salvar o Git não vê nada.

### Depois de publicar: o Fabric IQ MCP

Lembra do pedido do Henrique na reunião? Ele queria mandar uma mensagem às seis da manhã, "quanto a gente faturou ontem?", e receber o número. A Mariana anotou como fase 2. O **Fabric IQ MCP** é o caminho para essa fase 2.

O Fabric IQ é a camada de consumo do Power BI. Depois que o modelo está publicado no serviço, qualquer agente compatível com MCP consegue consumi-lo. 

O servidor não tem uma ferramenta de "responder em linguagem natural". Quem monta a pergunta é o agente: ele lê o modelo, escolhe as medidas, escreve o DAX e explica o número. **E é aqui que o trabalho do Dia 1 se paga.** Se a medida se chama `Faturamento Faturado`, tem a descrição do catálogo e não existe nenhuma medida chamada só "Faturamento", o agente acerta. Se o modelo tivesse `Soma de Valor` e `Valor 2`, ele chutaria, do mesmo jeito que as três planilhas da diretoria.

Três características tornam o Fabric IQ seguro para entregar para a diretoria:

- **É só leitura.** Ele não cria, não muda e não apaga nada.
- **Respeita as permissões de quem pergunta.** Cada pessoa entra com a conta da empresa (Microsoft Entra ID) e só vê o que já veria no Power BI. RLS e OLS continuam valendo: quando os gerentes ganharem acesso só à própria unidade, o agente também vai responder só sobre a unidade deles.

E ele já funciona em vários lugares: Microsoft 365 Copilot, Copilot Studio, Microsoft Foundry, GitHub Copilot CLI, ChatGPT e agentes próprios. Um bot de WhatsApp para o Henrique seria um agente próprio, com o Fabric IQ por trás.

### Um cuidado que vale para os dois

O MCP não aumenta o acesso de ninguém aos dados, mas **move os dados**. Metadados e resultados de consultas vão para a ferramenta de IA e, de lá, para o provedor do modelo de linguagem. Por isso o `AGENTS.md` proíbe consultas por paciente: para conferir número, a IA usa só totais. Num projeto real, essa movimentação de dados precisa estar coberta pela política de IA da empresa, e não só pela segurança do Power BI.

A documentação oficial:

- [Power BI MCP servers overview | Microsoft Learn](https://learn.microsoft.com/en-us/power-bi/developer/mcp/mcp-servers-overview)
- [Power BI Authoring MCP server | Microsoft Learn](https://learn.microsoft.com/en-us/power-bi/developer/mcp/power-bi-authoring-mcp?tabs=manual)
- [Get started with the Fabric IQ MCP server | Microsoft Learn](https://learn.microsoft.com/en-us/fabric/iq/connectors/fabric-iq-mcp)

---

## 2. Skill `medidas-dax`: o DAX sai do catálogo

Ontem, a Mariana não deixou a IA escrever nenhuma medida. Primeiro ela definiu cada uma no catálogo, com a regra, o dono e o número de referência. Agora o catálogo está aprovado e o MCP está conectado: a IA tem tudo o que precisa para construir.

Daria para pedir só "crie as medidas do catálogo". O resultado seria previsível: as 41 linhas criadas de uma vez, com nomes parecidos, espalhadas por tabelas aleatórias, sem conferência nenhuma, e talvez com o DAX "melhorado" no caminho. A skill `medidas-dax` existe para que isso saia **sempre do mesmo jeito**: do catálogo, na ordem certa e conferido.

### O catálogo é a fonte da verdade

A regra central da skill é que **ela não inventa e não corrige DAX por conta própria.** Só entra no modelo o que está com `Status = Aprovada` no catálogo. As medidas pendentes (hoje: Pacientes Cadastrados, % Meta Faturamento, % Meta Atendimentos, % Taxas e % SUS) ficam de fora e aparecem na lista "Preciso da sua confirmação", com a dúvida de cada uma.

Nome, pasta, formato e descrição vêm do catálogo sem mudar uma letra. O DAX do catálogo é um rascunho numa linha só: a skill formata, mas não mexe na lógica. Se o rascunho estiver errado, ela para e mostra o problema, e a correção vai **primeiro para o catálogo** (pela skill `bus-matrix`) e só depois para o modelo. Assim, catálogo e modelo nunca contam histórias diferentes. Cada medida ainda leva uma anotação com o ID do catálogo (`M03`, `T01`…): daqui a seis meses, qualquer pessoa encontra a linha que explica aquela medida.

### Uma tabela só para as medidas

Todas as medidas vão para uma tabela separada, a `_Medidas`, organizadas nas pastas do catálogo: Volume, Faturamento, Pacientes, Metas, Laudos e Crescimento. O sublinhado no nome coloca a tabela no topo da lista de campos. Ela tem uma única coluna, oculta, e é isso que faz o Desktop mostrar o ícone de calculadora. E ela não tem relacionamento com nada: não filtra e não é filtrada.

A exceção são as quatro colunas calculadas (Idade no Atendimento, Faixa Etária, Dias Úteis até a Liberação e Laudo no Prazo), que ficam em `f_atendimento`. Coluna é atributo da linha, não medida.

### Validar antes de criar

É aqui que o MCP faz diferença. Antes de criar cada medida, a IA roda a fórmula numa consulta de teste, sem gravar nada no modelo:

```dax
DEFINE
    MEASURE _Medidas[Faturamento Faturado] =
        SUM ( f_atendimento[Valor] )
EVALUATE
ROW ( "Teste", [Faturamento Faturado] )
```

Se a fórmula tiver erro, ele aparece aqui, e não no relatório, na frente da CFO.

### Criar em fases

Medida derivada depende da medida base: o Ticket Médio não existe sem o Faturamento Faturado e os Atendimentos. Por isso a skill cria em fases, na ordem das dependências, e **confere cada fase antes de seguir**. Cada fase é uma transação: se uma medida falhar, nada daquela fase entra, e o modelo não fica pela metade.

| Fase | O que cria | O que confere |
|---|---|---|
| 1 | A tabela `_Medidas` e as 4 colunas calculadas | Ícone de calculadora; Faixa Etária com 4 faixas; Laudo no Prazo com verdadeiro, falso e vazio |
| 2 | As medidas base (Atendimentos, Faturado, Recebido, Pacientes, Metas, Laudos) | **Faturamento Faturado 2025 = R$ 4.237.874,85**. Se não bater, para tudo |
| 3 | Derivadas simples (Ticket Médio, % Laudos no Prazo, Taxas, A Receber) | Ticket Médio na casa de R$ 80; percentuais entre 0 e 100% |
| 4 | Metas proporcionais | Mês fechado = meta cheia; dezembro/2026 menor que a meta cheia |
| 5 | Mesmas unidades e crescimento | Recreio fora do comparativo, com crescimento em branco (não infinito) |
| 6 | Grupo de cálculo Comparação de Período | Dezembro compara 1 a 10/12 com 1 a 10/11, não com novembro inteiro |

**Na aula, fazemos as fases 1 e 2.** Elas cobrem o essencial do método: a estrutura, as colunas e as medidas base, com o critério de aceite da CFO conferido. As fases 3 a 6 seguem exatamente o mesmo caminho e ficam para você terminar em casa.

### O grupo de cálculo (fase 6)

Vale entender a última fase, mesmo fazendo em casa. O CEO quer ver Faturado, Atendimentos, Ticket Médio e Pacientes contra o mês anterior e contra o ano anterior. Com medidas comuns, seriam 4 comparações × 7 medidas = **28 medidas** quase iguais. O **grupo de cálculo** resolve com 4 itens que valem para qualquer medida: Mês Anterior, Var % vs Mês Anterior, Ano Anterior e Var % vs Ano Anterior. No lugar da medida, cada item usa `SELECTEDMEASURE()`, que quer dizer "a medida que estiver no visual".

E ele já traz a regra do **mês aberto**. Os dados vão até 10/12/2026, então dezembro é comparado com 1 a 10 de novembro, e não com o mês inteiro. Foi exatamente esse erro que fez a planilha do comercial mostrar dezembro 65% abaixo de novembro.

### O gate

A skill trabalha em três momentos. **Antes de criar**, a IA mostra o plano (ID, nome, tabela, pasta, formato, fase e se a medida já existe), o que fica de fora e por quê, e as dúvidas, e espera a sua aprovação. **Durante**, ela vai uma fase por vez e fecha cada uma com uma tabela **Medida | Filtro | Esperado | Obtido | Bate?**. **Depois**, você salva no Desktop, confere o diff no Git e confere um número num visual.

> **Faça você: as medidas DAX (fases 1 e 2)**
>
> 1. Faça commit de tudo e crie uma branch: `git checkout -b medidas`.
> 2. Abra o `Golden_labs.pbip` no Desktop e confira se o MCP está conectado.
> 3. Peça:
>    ```
>    Crie as fases 1 e 2 das medidas DAX do catálogo de medidas.
>    ```
>    Repare que você não precisou dizer "numa tabela separada", "valide antes" nem "pule as pendentes": a skill já sabe.
> 4. Leia o plano e a lista "Preciso da sua confirmação". Aprove.
> 5. Acompanhe fase por fase. Na fase 2, o Faturamento Faturado de 2025 tem que bater **antes** de seguir.
> 6. Salve no Desktop (**Ctrl+S**). Sem isso, nada chega ao Git.
> 7. Confira o diff no VS Code: as medidas aparecem num arquivo novo, `tables/_Medidas.tmdl`.
> 8. Commit: `medidas: tabela _Medidas, colunas calculadas e medidas base`.
>
> **Em casa:** peça `Crie as fases 3 a 6 das medidas DAX do catálogo de medidas.` e repita o gate.

### O que conferir

- [ ] Cartão com Faturamento Faturado, filtro Ano = 2025: **R$ 4.237.874,85**
- [ ] Todas as medidas na `_Medidas`, com o ícone de calculadora, nas pastas do catálogo
- [ ] Nenhuma medida pendente criada e nenhuma medida fora do catálogo
- [ ] Passe o mouse sobre uma medida no painel de campos: a descrição é a definição de negócio do catálogo
- [ ] Em casa, depois da fase 6: Atendimentos de dezembro/2026 com o item **Mês Anterior** compara com 1 a 10 de novembro
- [ ] Em casa, depois da fase 3: **% Laudos no Prazo** conferido à mão numa amostra (o segundo critério de aceite)

### Cuidados

- **Não edite o TMDL à mão com o Desktop aberto.** Ao salvar, o Desktop sobrescreve a sua edição.
- **Confira em qual modelo o MCP está conectado.** Com dois PBIP abertos, a IA pode criar as medidas no arquivo errado.
- **Errou o DAX? Corrija no catálogo primeiro.** Se você corrigir só no modelo, o catálogo vira mentira na próxima conversa.
- **Medida que roda não é medida certa.** Ela só está pronta quando o número bate com uma referência.
- **Pendente continua pendente.** Se a diretoria aprovar uma medida nova, ela entra no catálogo pela skill `bus-matrix` e só depois vira DAX.

---

## 3. Os visuais da Visão Geral em PBIR

Com as medidas base no modelo, já dá para montar a primeira página do painel, a **Visão Geral**, que é a página que o Henrique abre na segunda de manhã.

Aqui o MCP não ajuda: ele trabalha no modelo semântico (tabelas, medidas, relacionamentos) e não cria visual. Para o relatório, a IA volta ao caminho do Dia 1 e escreve os arquivos do **PBIR**, com o Desktop **fechado**. Cada visual é uma pasta com um `visual.json` dentro da pasta da página, e cada `visual.json` diz três coisas: o tipo do visual, os campos que ele usa e a posição na página.

O que vai na página vem da bus matrix, e não da imaginação da IA. Para a Visão Geral, ela pede Faturamento Faturado, Atendimentos, Ticket Médio, Pacientes Atendidos, Pacientes Novos e % da meta, com comparação contra o mês e o ano anterior e uma linha de tendência mês a mês. Com só as fases 1 e 2 prontas, a página de hoje fica assim:

| Linha | Visuais |
|---|---|
| Filtros | Ano, Mês, Unidade e Convênio, mais a data da última atualização |
| KPIs | Faturamento Faturado, Atendimentos, Pacientes Atendidos e Pacientes Novos |
| Tendência | Faturamento Faturado por mês e Atendimentos por mês |

Ticket Médio e as comparações entram quando você terminar as fases 3 e 6 em casa, e o % da meta continua pendente no catálogo.

> **Faça você: os visuais da Visão Geral**
>
> 1. Salve e feche o Power BI Desktop. Crie uma branch: `git checkout -b relatorio`.
> 2. Peça:
>    ```
>    Crie os visuais da página Visão Geral conforme a bus matrix, usando só medidas que já existem na _Medidas. Sem formatação: só campos e posição.
>    ```
> 3. Confira o diff: uma pasta nova `visuals/` dentro da página, um `visual.json` por visual.
> 4. Abra o PBIP no Desktop. Com Ano = 2025, o cartão de Faturamento Faturado tem que mostrar **R$ 4.237.874,85**.
> 5. Commit: `relatorio: visuais da Visão Geral`.

---

## 4. Skill `tema-relatorio`: a identidade visual mora num arquivo

Os visuais da Visão Geral existem, mas com a cara padrão do Power BI. O pedido natural agora seria "deixa o relatório bonito". **Não desse jeito.**

Peça "deixa bonito" e a IA formata visual por visual: muda a cor deste gráfico, a fonte daquele cartão, a borda do outro. Cada `visual.json` ganha dezenas de linhas de formatação. Na próxima página, ela faz tudo de novo, um pouco diferente. E no dia em que o marketing trocar a cor da marca, são 40 arquivos para mexer. A skill `tema-relatorio` resolve isso com uma regra só: **a formatação vem do tema, nunca do visual.**

### O que é o tema JSON

O tema é um arquivo JSON com a identidade visual do relatório inteiro: cores, fontes, fundo, bordas e o padrão de cada tipo de gráfico. O Power BI aplica o tema em todos os visuais de uma vez. A divisão de responsabilidades fica clara:

| Vai no tema | Fica no `visual.json` |
|---|---|
| Paleta de cores das séries | Os campos (medidas e colunas) |
| Cores de bom, atenção e ruim | A posição e o tamanho |
| Fontes e tamanhos | O texto do título |
| Fundo da página e dos visuais, borda, sombra | |
| Rótulo ou eixo, por tipo de gráfico | |

Com isso, o `visual.json` fica pequeno, a IA erra menos ao criar visual, e trocar a identidade é trocar **um arquivo**. É por isso que a seção anterior pediu os visuais sem formatação.

### De onde vem a identidade

O Golden Labs é fictício, então a Mariana partiu do site de um laboratório de verdade, o Laboratório Granato ([Granato Laboratório | Exames Laboratoriais no Centro do Rio de Janeiro](https://www.laboratoriogranato.com.br/)), como referência. A IA leu o CSS do site e o logo e montou os **tokens**, que são as cores com nome e função:

| Token | Cor | De onde veio | Para que serve |
|---|---|---|---|
| Principal | `#0A7692` petróleo | Cor do logo e a mais usada no CSS | 1ª cor dos gráficos, destaques |
| Escura | `#004D56` | Variável `--cor-escura` do site | Valores dos cartões |
| Clara | `#E0F7FA` | Variável `--cor-clara` do site | Gradientes |
| Destaque | `#0284C7` | `--cor-terciaria`, escurecida | 3ª cor dos gráficos |
| Fundo | `#F3F8FA` | Derivado da Principal | Fundo da página, visuais em branco por cima |

A linha Destaque merece atenção. A cor original do site (`#0EA5E9`) tinha contraste de 2,8:1 contra o fundo branco, e abaixo de **3:1** uma barra fina some na tela de projeção da reunião de diretoria. A skill confere o contraste de cada cor, escurece o tom quando precisa e avisa qual mudou. 

O mesmo vale para a fonte: o site usa Montserrat, mas o tema usa **Segoe UI**, porque fonte da web não vai junto com o relatório. No navegador de quem não tem a fonte instalada, o Power BI troca por outra e o layout quebra.

### As regras que a skill já sabe

A primeira é **rótulo ou eixo, nunca os dois.** No gráfico de linha, o que importa é a tendência, então ele leva eixo e grade, sem rótulo. Na coluna e na barra, o número já está escrito na barra, então leva rótulo e dispensa o eixo de valor.

A segunda é que **cor tem significado.** Verde, âmbar e vermelho servem só para bom, atenção e ruim, como no % da meta. Nunca como cor de série: num gráfico de convênios com o SUS em vermelho, a diretoria vai achar que é um alerta.

A terceira é que **as duas primeiras cores são opostas**: petróleo e laranja. Num gráfico Faturado x Recebido, as duas séries nunca se confundem.

E a última: **nada de terceiros no relatório.** O site serviu de referência para as cores; o logo e o nome do laboratório de referência não entram.

### Como a skill aplica o tema no PBIR

O tema não é colado dentro dos visuais. Ele é **registrado** no relatório, em dois lugares:

```
Golden_labs.Report/
├── StaticResources/
│   └── RegisteredResources/
│       └── GoldenLabs.json      ← o tema
└── definition/
    └── report.json              ← aponta para o tema
```

No `report.json`, a skill acrescenta o `customTheme` (qual tema usar) e um pacote `RegisteredResources` (onde o arquivo está), sem mexer no tema base do Power BI. Como ela edita arquivos, vale a regra do Dia 1: **Desktop fechado**.

O gate desta skill tem um teste simples. Se a identidade mudou, a IA mostra a tabela de tokens e o contraste de cada cor e espera a sua aprovação. Depois de aplicar, você confere o diff, e **nenhum `visual.json` pode aparecer nele.** Se apareceu, a IA formatou visual por visual.

> **Faça você: o tema do relatório**
>
> 1. Faça commit dos visuais e crie uma branch: `git checkout -b tema`.
> 2. Feche o Power BI Desktop.
> 3. Peça:
>    ```
>    Aplique o tema do Golden Labs no relatório.
>    ```
>    Repare que você não precisou dizer as cores, a fonte nem "rótulo ou eixo": a skill já sabe.
> 4. Confira o diff no VS Code: um arquivo novo em `RegisteredResources/`, mudanças no `report.json` e **nenhum `visual.json`**.
> 5. Abra o PBIP no Desktop e confira a Visão Geral.
> 6. Commit: `relatorio: tema Golden Labs`.
> 7. **Desafio (opcional):** numa branch nova, peça o tema da **sua** empresa, a partir do site dela. Leia a tabela de tokens antes de aprovar.

**Atalho sem IA:** no Desktop, **Exibir → Temas → Procurar temas** e escolha o arquivo `golden-labs-tema.json`, na pasta da skill. Ao salvar, o Desktop grava no PBIR os mesmos dois trechos que a skill escreveria.

### O que conferir

- [ ] Fundo da página em cinza-azulado claro, visuais brancos com borda arredondada
- [ ] A primeira série dos gráficos em petróleo `#0A7692`
- [ ] Gráfico de linha com eixo e sem rótulo
- [ ] Valores dos cartões em petróleo escuro
- [ ] Em **Exibir → Temas**, o tema aparece como "Golden Labs"
- [ ] Nenhum `visual.json` alterado no commit

### Cuidados

- **Formatação no visual vence o tema.** Se um visual não mudou, abra o `visual.json` dele: alguém formatou à mão. Tire a formatação local e deixe só o conteúdo.
- **Não edite o tema com o Desktop aberto.** Ao salvar, o Desktop sobrescreve a sua edição.
- **Cor nova é decisão de marca, não do gráfico.** Quem pediu "esse gráfico em vermelho" quer dizer alguma coisa. Pergunte o quê, e mude no tema, não no visual.
- **Faça o tema antes de ter muitas páginas.** Com 5 páginas formatadas à mão, aplicar o tema vira caça a `visual.json`.

---

## 5. Dever de casa: auditoria e documentação

O relatório está de pé. Antes de entregar para a diretoria, faltam duas etapas que quase todo projeto pula: **conferir** se o projeto segue as boas práticas e **documentar** o que foi construído. A IA diz "pronto" cedo demais, e a documentação escrita à mão fica velha na primeira mudança. As duas etapas viram skill, como todo o resto, e já estão no repositório do workshop, nas pastas das duas ferramentas:

```
.claude/skills/          ← Claude Code
├── auditoria-modelo/
└── documentacao-modelo/
.github/skills/          ← GitHub Copilot
├── auditoria-modelo/
└── documentacao-modelo/
```

### O que é o Best Practice Analyzer

Quem trabalha com modelos semânticos há algum tempo conhece o **Best Practice Analyzer**, o BPA. Ele nasceu dentro do **Tabular Editor**, a ferramenta externa mais usada para editar modelos do Power BI. A versão 2 do Tabular Editor é gratuita e de código aberto e abre direto do Power BI Desktop, pela aba **Ferramentas Externas**.

A ideia do BPA é simples: uma **lista de regras** que varre o modelo inteiro e aponta cada objeto fora do padrão. Cada regra é uma condição escrita em JSON ("toda coluna numérica que não se soma deve ter `summarizeBy` igual a nenhum", por exemplo), com uma categoria e uma severidade. A equipe de Power BI da Microsoft publicou um conjunto padrão com dezenas de regras, organizadas em categorias como:

| Categoria | Exemplos de regra |
|---|---|
| **Desempenho** | Evitar ponto flutuante (`double`) em colunas de valor; remover as tabelas de data automáticas; evitar relacionamentos bidirecionais |
| **Expressões DAX** | Usar `DIVIDE` em vez de `/`; evitar `IFERROR` |
| **Prevenção de erros** | Marcar a tabela de datas; não deixar relacionamento sem chave |
| **Formatação** | Toda medida com formato; colunas numéricas sem soma automática; chaves estrangeiras ocultas |
| **Manutenção** | Toda medida com descrição; nenhuma tabela sem uso |

O mesmo conjunto de regras também roda no Fabric, em notebooks, pela biblioteca Semantic Link Labs. É a forma de auditar automaticamente os modelos já publicados.

O BPA é ótimo, mas tem dois limites. Ele **só enxerga o modelo**, não o relatório. E ele **não conhece o seu negócio**: sabe que `/` deveria ser `DIVIDE`, mas não sabe que Atendimentos nunca pode ser `COUNTROWS` nem que faturamento pelo preço de tabela dá 40% a mais.

### Skill `auditoria-modelo`: o BPA da casa

A skill `auditoria-modelo` faz o papel do BPA, com as duas lacunas preenchidas. Ela lê o TMDL **e** o PBIR, e confere as regras técnicas **e** as regras do `AGENTS.md`. São 33 regras em quatro grupos:

| Grupo | Exemplos |
|---|---|
| **Modelo** | Auto date/time ligado, relacionamento bidirecional, recepcionista ligada à unidade, calendário ligada pela coluna com hora |
| **Colunas** | ID visível, ano sendo somado, `Valor` como `double` |
| **Medidas e DAX** | Medida sem descrição, medida fora do catálogo ou pendente, `/` em vez de `DIVIDE`, `IFERROR`, Atendimentos com `COUNTROWS` |
| **Relatório** | Campo que não existe mais, dado de paciente num visual, título com "Faturamento" sem qualificador, cor formatada à mão em vez do tema |

Cada achado tem uma severidade:

| Severidade | O que significa |
|---|---|
| **Erro** | Número errado, regra de negócio quebrada ou LGPD. Não publique. |
| **Aviso** | Funciona, mas vai dar problema |
| **Info** | Acabamento |

E a regra mais importante: **a auditoria não corrige.** Ela entrega a lista, você escolhe o que corrigir, e cada correção vai para a skill dona do assunto. Erro de DAX volta para o catálogo primeiro, como no `medidas-dax`. O relatório também traz uma seção **"Passou"**, com as regras que não tiveram achado. Uma auditoria que só lista o que falhou não prova que o resto foi checado.

O BPA e a skill não competem. Num projeto real, vale rodar os dois: o BPA cobre a parte técnica com regras testadas por muita gente, e a skill cobre o relatório e o negócio.

### Skill `documentacao-modelo`: a documentação sai do projeto

A skill `documentacao-modelo` gera a documentação **a partir do próprio projeto**: o TMDL, o PBIR, o catálogo e o `AGENTS.md`. Ela cria uma pasta `Docs/` com quatro arquivos:

```
Docs/
├── README.md      ← o projeto, o critério de aceite, as pendências
├── modelo.md      ← diagrama, tabelas e grão, relacionamentos
├── medidas.md     ← dicionário de medidas, por pasta
└── relatorio.md   ← páginas, filtros e visuais
```

Cada fonte responde pelo que sabe. O **texto** de cada medida (definição, dono, pergunta de negócio) vem do catálogo, e o **DAX** vem do TMDL, porque é o que roda de verdade. O diagrama do modelo sai em **Mermaid**, um formato de texto que o GitHub e o VS Code desenham sozinhos. Quando o catálogo e o modelo discordam, a skill não esconde: lista numa seção "Divergências". E como tudo é gerado, mudou o modelo, gera de novo, e o diff da documentação mostra exatamente o que mudou.

> **Faça você: auditoria**
>
> 1. Salve no Desktop (**Ctrl+S**) e crie uma branch: `git checkout -b auditoria`.
> 2. Peça a auditoria:
>
>    **No GitHub Copilot** (VS Code, painel de chat, modo **Agent**):
>    ```
>    Faça a auditoria do modelo e do relatório do Golden Labs seguindo a skill auditoria-modelo. Não corrija nada: só me entregue os achados.
>    ```
>    Se o Copilot não usar a skill, aponte o arquivo no pedido: `#file:.github/skills/auditoria-modelo/SKILL.md`.
>
>    **No Claude Code** (terminal ou extensão):
>    ```
>    /auditoria-modelo
>    ```
>    ou em português: `Audite o modelo e o relatório antes de publicar.`
>
> 3. Leia o resumo e o arquivo `Knowledge (Silver)/auditoria/<data> auditoria.md`. Confira a seção **"Passou"**.
> 4. Escolha **um erro ou dois avisos** e peça a correção:
>    ```
>    Corrija os achados DAX02 e COL02, cada um pela skill certa.
>    ```
> 5. Rode a auditoria de novo e confira se os achados sumiram.
> 6. Commit: `qualidade: auditoria e correções`.
> 7. **Opcional:** rode também o BPA do Tabular Editor 2 (Ferramentas Externas) e compare: o que um pegou e o outro não?

> **Faça você: documentação**
>
> 1. Com a auditoria sem erros, peça:
>
>    **No GitHub Copilot** (modo **Agent**):
>    ```
>    Gere a documentação do modelo e do relatório do Golden Labs seguindo a skill documentacao-modelo.
>    ```
>    Se precisar: `#file:.github/skills/documentacao-modelo/SKILL.md`.
>
>    **No Claude Code:**
>    ```
>    /documentacao-modelo
>    ```
>    ou `Documente o modelo para a entrega à diretoria.`
>
> 2. Leia a lista de divergências antes de aprovar.
> 3. Abra o `Docs/modelo.md` no VS Code (**Ctrl+Shift+V** para a pré-visualização) e confira o diagrama.
> 4. Escolha **três medidas** no `Docs/medidas.md` e compare com o catálogo.
> 5. Commit: `docs: documentação do modelo e do relatório`.
> 6. **Desafio:** mude a descrição de uma medida no catálogo, aplique no modelo, gere a documentação de novo e veja o diff.

### O que conferir

- [ ] A auditoria lista o que **passou**, não só o que falhou
- [ ] Nenhum **Erro** aberto antes de publicar
- [ ] Os achados foram corrigidos pela skill certa, e o catálogo mudou antes do modelo quando o erro era de DAX
- [ ] A pasta `Docs/` tem os 4 arquivos, cada um com a data e o commit de quando foi gerado
- [ ] O diagrama Mermaid aparece desenhado no GitHub
- [ ] Nenhum dado de paciente no relatório de auditoria nem na documentação

### Cuidados

- **Auditar e corrigir são duas etapas.** Se a IA corrigir durante a auditoria, você não sabe o que estava errado.
- **Auditoria verde não é número certo.** As regras pegam o padrão. O número só está certo quando bate com a referência.
- **Não edite a pasta `Docs/` à mão.** Na próxima geração, a sua edição some. Mude a fonte (catálogo, descrição da medida, `AGENTS.md`) e gere de novo.
- **Regra nova vai para a skill.** Achou um problema que a auditoria não pegou? Acrescente a regra na `auditoria-modelo`, nas duas pastas, e faça commit.

---

## Fechamento do Dia 2

### O seu repositório agora

```
Golden-Labs/
├── AGENTS.md
├── CLAUDE.md
├── Golden_labs.pbip
├── Golden_labs.SemanticModel/
│   └── definition/tables/_Medidas.tmdl   ← as medidas, com o ID do catálogo
├── Golden_labs.Report/
│   ├── definition/pages/.../visuals/     ← os visuais da Visão Geral
│   └── StaticResources/RegisteredResources/GoldenLabs.json   ← o tema
├── Transcripts (Raw)/
├── Knowledge (Silver)/                   ← ata, bus matrix, catálogo (e a auditoria, depois do dever de casa)
├── Docs/                                 ← depois do dever de casa
├── .claude/skills/                       ← as skills do Claude Code
└── .github/skills/                       ← as skills do Copilot
```

### O que você aprendeu

1. **O MCP deixa a IA testar antes de entregar.** Com o modelo aberto, ela roda a medida e confere o número em vez de escrever às cegas. Depois de publicado, o Fabric IQ deixa a diretoria perguntar ao mesmo modelo.
2. **O catálogo manda no DAX.** A IA constrói o que foi aprovado, na ordem das dependências, e a correção sempre passa pelo catálogo primeiro.
3. **Cada parte do Power BI tem o seu caminho.** Modelo pelo MCP, relatório pelos arquivos do PBIR.
4. **A formatação mora no tema.** O visual guarda o conteúdo; a identidade fica num arquivo só.
5. **Verificar não é opcional.** A auditoria pega o padrão, a referência confere o número, e a documentação sai do projeto, não da memória.

O caminho dos dois dias foi sempre o mesmo: **primeiro você escreve o que é certo, depois a IA constrói em cima.** A IA só é tão boa quanto as definições, as regras e os padrões que você deu a ela.
