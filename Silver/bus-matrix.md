---
created: 2026-12-15
status: v1
tags:
  - bus-matrix
  - modelagem
source:
  - "[[2026-12-14 Reunião diretoria - ata]]"
  - "[[2026-12-14 Reunião diretoria - painel de gestão]]"
---
# Bus matrix: Golden Labs

**Base:** `AGENTS.md`, ata de 14/12/2026 e modelo semântico `Golden_labs_gabarito.SemanticModel`.
**Catálogo de medidas:** [[catalogo-de-medidas.csv]] (uma linha por medida, mesmos IDs citados abaixo).

## 1. Processos de negócio e grão

| Processo | Fato | Grão | Data que posiciona no tempo | Medidas |
|---|---|---|---|---|
| **Atendimento** | `f_atendimento` | 1 item (exame ou taxa) de um atendimento | `f_atendimento[Data Atendimento]` (relação ativa) | M01, M02, M03, M05, M14, M20 a M22, M24 a M33 |
| **Recebimento** | `f_atendimento` + `d_convenio[Prazo de Pagamento (dias)]` | 1 item | Data Atendimento + prazo do convênio (calculada na medida) | M04, M23 |
| **Laudo** | `f_atendimento` | 1 item com laudo (sem taxas e sem cancelados) | `f_atendimento[Data Liberação]` (relação inativa, `USERELATIONSHIP`). Pendentes: Data Atendimento | M10, M11, M12, M19 |
| **Meta** | `f_meta` | 1 mês × unidade | `f_meta[Mês]` (dia 1 do mês) | M08, M09, M15 a M18 |
| **Cadastro de paciente** | `d_paciente` | 1 paciente | `d_paciente[Data de Cadastro]` (sem relacionamento, filtro na medida) | M06, M07 |

Nenhum processo novo apareceu na ata além destes cinco.

## 2. A matriz

| Processo | Grão | Calendário | Unidade | Paciente | Convênio | Procedimento | Recepcionista |
|---|---|---|---|---|---|---|---|
| Atendimento | Item | X | X | X ¹ | X | X | X ² |
| Recebimento | Item | X ³ | X | X ¹ | X | X | X ² |
| Laudo | Item com laudo | X ⁴ | X | X ¹ | X | X | X ² |
| Meta | Mês × unidade | X (mês/ano) ⁵ | X | — ⁶ | — ⁶ | — ⁶ | — ⁶ |
| Cadastro de paciente | Paciente | X ⁷ | — ⁸ | X ¹ | — ⁸ | — ⁸ | — ⁸ |

**Dimensões conformadas:** Calendário e Unidade. São as únicas que ligam Atendimento e Meta, e é por elas que dá para comparar realizado com meta. Qualquer visual de % da meta só pode ter Calendário (mês ou ano) e Unidade nos eixos.

**Atributo na fato:** `f_atendimento[Faixa Etária]` (C02) depende da data do atendimento, por isso vive na fato e não em `d_paciente`.

## 3. Notas e exceções

1. **Paciente, LGPD.** Corte só por atributos agregados (Cidade → Bairro, Faixa Etária, Sexo). Nunca por `ID Paciente`. Toda medida de paciente retorna vazio com menos de 10 pacientes no grupo. A localização é sempre a hierarquia `Cidade > Bairro` ("Centro" existe em 3 cidades).
2. **Recepcionista.** Pode cortar o atendimento (análise de equipe), mas `d_recepcionista[ID Unidade]` é **lotação** e não leva à unidade. A unidade é sempre `f_atendimento[ID Unidade]` (os volantes são lotados no Centro).
3. **Recebimento.** A data é calculada na medida (Data Atendimento + prazo do convênio), não há relacionamento físico. É previsão pelo contrato, não baixa real. Dois limites:
   - A `Calendário` vai até 31/12/2027 e cobre o limite conservador de 09/04/2027 (10/12/2026 + prazo máximo de 120 dias). A medida de recebimento ainda precisa calcular e aplicar a data prevista; estender a calendário não cria a medida.
   - A base começa em 02/01/2025. O Recebido de jan a abr/2025 pode estar **incompleto**, porque atendimentos de 2024 que seriam pagos nesses meses não estão nos dados. `Calendário[Recebimento Potencialmente Incompleto]` sinaliza esse período com base no prazo máximo de 120 dias; a coluna não recupera o histórico nem cria alertas automáticos. Os futuros visuais e medidas devem indicar a limitação também em totais que incluam essas datas.
4. **Laudo.** Liberados e no prazo usam a data de liberação (relação inativa). Pendentes (liberação em branco) não têm essa data e são posicionados pela data do atendimento. Taxas (`d_procedimento[Setor] = "Atendimento"`) e cancelados (`Qtde Item = 0`) não têm laudo. Dia útil = `Calendário[Dia Útil]` (seg a sex, sem `feriados_rj`; sábado não conta).
5. **Meta × Calendário.** `f_meta[Mês]` liga ao dia 1 do mês. A meta só pode ser lida por **mês ou ano, nunca por dia**. No mês aberto, a meta é proporcional aos dias úteis decorridos até a última data com dados (10/12/2026).
6. **Meta × Paciente, Convênio, Procedimento, Recepcionista.** A meta existe só por mês × unidade. Não há como responder a esses filtros: os percentuais de meta (M17, M18) retornam vazio quando eles estão filtrados.
7. **Cadastro × Calendário.** `d_paciente[Data de Cadastro]` não tem relacionamento com a `Calendário`. O período é lido na medida (MIN e MAX da `Calendário`). Pacientes cadastrados desde 2010 (migração) ficam fora da calendário, mas entram na base acumulada.
8. **Cadastro × Unidade, Convênio, Procedimento, Recepcionista.** O paciente não tem unidade nem convênio no cadastro: esses vêm do atendimento. Por isso **Pacientes Cadastrados (M06) não responde** aos filtros de unidade e convênio do painel. Pacientes Novos (M07) responde, porque exige um atendimento no período (cruza Cadastro com Atendimento).
9. **Convênio.** `d_convenio[Status]` serve só para a lista de contratos vigentes. Nenhuma medida filtra `Status = "Ativo"` (a Sol Nascente faturou até jun/2025).
10. **Crescimento mesmas unidades.** Só entra a unidade com `d_unidade[Data de Inauguração]` anterior ao início do período de comparação (os dois períodos completos). O Recreio (02/03/2026) aparece como "Unidade nova", com faturamento e sem percentual.

## 4. Rastreabilidade

### Página → medidas

| Página | Medidas |
|---|---|
| Visão Geral | M03 Faturamento Faturado, M01 Atendimentos, M14 Ticket Médio, M05 Pacientes Atendidos, M07 Pacientes Novos, M17/M18 % da Meta. Comparações: T01 a T04 (mês e ano anterior, até o mesmo dia) |
| Financeiro | M03 x M04 (Faturado x Recebido), M20 Taxas, M21 % Taxas, M22 % SUS, M23 Faturamento a Receber. Convênio e prazo: `d_convenio[Convênio]`, `d_convenio[Prazo de Pagamento (dias)]` |
| Unidades e Metas | M03, M01, M08, M09, M15 a M18, M24 a M33 (mesmas unidades, faturado ao lado de volume), M33 Situação da Unidade |
| Pacientes | M06 Cadastrados, M05 Atendidos, M07 Novos, C02 Faixa Etária, hierarquia `Cidade > Bairro` |
| Laudos | M19 % Laudos no Prazo, M10, M11, M12 Pendentes. Cortes: `d_procedimento[Setor]`, `d_procedimento[Realização]` (Interno x Apoio) |

### Medida → página

Toda medida tem página, com três exceções que existem só para servir outras:

- **M02 Exames Realizados:** entra no painel pelo crescimento de exames mesmas unidades (M30 a M32). Se a diretoria quiser o número solto, cabe na Visão Geral ou em Unidades e Metas.
- **M13 Data Última Atualização:** auxiliar (mês aberto e meta proporcional). Pode ir no rodapé de todas as páginas ("dados até 10/12/2026").
- **C01 Idade no Atendimento:** oculta, só alimenta C02.

### Definição → medida

| Definição aprovada | Medidas |
|---|---|
| Atendimento | M01 |
| Exames Realizados | M02 |
| Faturamento Faturado | M03 |
| Faturamento Recebido | M04, M23 |
| Valor | M03, M04 (sempre `f_atendimento[Valor]`, nunca o preço de tabela) |
| Ticket Médio | M14 |
| Crescimento (mesmas unidades) | M24 a M33 |
| Mês aberto | T01 a T04, M13, M15, M16 |
| Meta | M08, M09, M15 a M18 |
| Unidade | Todas: unidade sempre por `f_atendimento[ID Unidade]` |
| Pacientes (3 conceitos) | M05, M06, M07 |
| Paciente Novo | M07 |
| Faixa Etária | C01, C02 |
| Localização | Hierarquia `d_paciente[Cidade > Bairro]` (sem medida própria) |
| Laudo no Prazo | C03, C04, M10, M11, M12, M19 |
| Status do convênio | Regra negativa: nenhuma medida filtra por status |
