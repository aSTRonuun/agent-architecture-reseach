# Protocolo Pré-Registrado — Benchmark 1: Custo de Substituição do Provedor

> **Status:** `RASCUNHO (pré-congelamento — concluir na Atividade 4, antes da Atividade 6/7)`
> **Data de congelamento:** `[PREENCHER NA ATIVIDADE 4]`
> **Commit de congelamento (este repo):** `[PREENCHER HASH]`
> **Commit de congelamento (repo experimental):** `[PREENCHER HASH]`
> **Versão das dependências congeladas:** `[PREENCHER]`

Baseado em `2-textuais/3-metodologia.tex` (Atividades 1, 3, 4, 5, 6, 7 e 8; Quadro 4.1) e nas decisões herdadas A04, A07–A10, A12, A19 e A31. Precedente metodológico: Mo et al. (2023).

---

## 1. Desenho experimental (4 trocas)

- **Variável independente:** presença/ausência da camada de *harness* (**Versão H** vs. **Versão D**).
- **Cenários (2 × 2 = 4 trocas independentes):**
  1. **Cenário comum:** fluxo com chamada de ferramentas determinísticas (~3 ferramentas, ~3 pontos de chamada ao modelo no código de negócio).
  2. **Cenário com recurso específico de provedor:** **saídas estruturadas com esquema estrito** — Anthropic (`output_config.format`) vs. OpenAI (`response_format` com `json_schema`, `strict: true`, `additionalProperties: false`, obrigatoriedade de campos e tratamento explícito de `refusal`).
- **Provedores:**
  - **Anthropic:** `claude-haiku-5-5` (Claude Haiku 5.5)
  - **OpenAI:** `gpt-6-luna` (GPT-6 Luna)
- **Itens a fixar antes do congelamento (Atividade 4):**
  - [ ] Provedor de origem (A → B) e ordem exata de execução das 4 trocas *(declarar no texto para transparência de efeito de aprendizado no tempo)*.
  - [ ] API oficial da OpenAI adotada (`Responses API` vs. `Chat Completions API`, considerando eventuais restrições de *tool calling* no `gpt-6-luna`) e valor fixo de `reasoning_effort`.
  - [ ] Validação prática dos esquemas estritos e tratamento de `refusal` nas documentações/APIs ativas de `claude-haiku-5-5` e `gpt-6-luna`.
  - [ ] Orçamento máximo de API estimado e aprovado. *(Fallback declarado: se o orçamento inviabilizar chamadas reais, o cenário comum pode usar provedor simulado determinístico, declarando a perda de força da métrica comportamental e registrando o cenário de saídas estruturadas como não executado.)*

---

## 2. Isolamento de ramos e política da Versão D (A07, A12, A31)

### Isolamento de ramos Git (no repositório experimental)
- Os ramos iniciais do *Benchmark* 1 partem da Atividade 5 contendo **exclusivamente o adaptador do provedor comercial de origem** (ex.: Anthropic).
- O adaptador do modelo auto-hospedado (**vLLM**, compatível com API OpenAI) entra **apenas em ramo separado** antes do piloto (Atividade 9), evitando antecipar código compatível com OpenAI durante a medição do B1.
- O adaptador do segundo provedor comercial surge somente na execução da Atividade 7, a partir de ramos limpos e isolados para cada uma das 4 trocas.

### Política de implementação da Versão D (A07)
- A Versão D segue a **documentação oficial / *quickstart* do provedor**, com uso idiomático do SDK: **sem dispersão artificial** e **sem camada de abstração própria** disfarçada.
- Executa, no código de negócio ou pelos recursos nativos do SDK, as mesmas funções oferecidas pela camada à Versão H (saídas estruturadas, ciclo de ferramentas, histórico de mensagens, *retry* e registro de eventos), sobre o mesmo caso de uso, *prompts*, ferramentas e número fixo de pontos de integração (~3 *call sites* declarados explicitamente na validade externa).
- **Revisão independente obrigatória (Atividade 6):** antes de executar qualquer troca do B1, o código da Versão D será revisado pelo orientador ou por um par técnico independente para confirmar aderência idiomática ao SDK e mitigar viés do experimentador.
  - [ ] Registrar no fechamento da Atividade 6: revisor, data, apontamentos recebidos e commit pós-revisão.

### Decisão arquitetural prévia para saídas estruturadas na Versão H (ADR-02, Atividade 3)
- Fixar em ADR, **antes da implementação**, como o *harness* expõe saídas estruturadas estritas:
  - *(Opção A)* parâmetro específico do provedor repassado pela camada; ou
  - *(Opção B)* opção neutra traduzida pelos adaptadores.
- Regra de contagem: na Versão H, **qualquer parâmetro ou restrição específica de provedor presente no código de negócio conta como ponto de dependência direta**.

---

## 3. Critério operacional de equivalência funcional (A19)

Como saídas de LLMs variam entre execuções mesmo com parâmetros fixos, a suíte comum de equivalência **não exige igualdade textual bit a bit**. A aprovação exige que H e D passem integralmente nas mesmas asserções determinísticas:
1. Resultado de negócio correto para cada caso de uso testado;
2. Chamadas de ferramentas equivalentes (nomes corretos e argumentos semanticamente/estruturalmente equivalentes);
3. No cenário estruturado: conformidade 100% ao esquema JSON estrito definido na Atividade 1 e tratamento correto do caso de recusa (`refusal`).

---

## 4. Checklist objetivo da troca de provedor (A08 — congelar antes da Atividade 7)

Uma troca só é considerada **completa** quando todos os itens abaixo forem satisfeitos no ramo isolado correspondente:
- [ ] Provedor de destino configurado e ativo; nenhuma referência residual ao SDK do provedor anterior ativa no fluxo principal do cenário avaliado.
- [ ] Na Versão H: novo adaptador implementado (reaproveitado entre os dois cenários e **contabilizado em ambos**), configuração ajustada e eventuais mudanças exigidas no código de negócio pelo ADR-02 aplicadas.
- [ ] Na Versão D: chamadas ao SDK, definição de ferramentas, esquemas estruturados e tratamento de `refusal` reescritos nos pontos de integração.
- [ ] Suíte comum de equivalência funcional executada e **100% verde** (registrando log completo de execução).
- [ ] Registro de eventos validado para o novo provedor.
- [ ] Commit da troca fechado e métricas extraídas de forma reproduzível sobre o intervalo de commits exato.

---

## 5. Métricas e instrumentos de extração (Quadro 4.1, A09, A10)

| Dimensão | Métrica | Papel | Instrumento / fonte |
| :--- | :--- | :---: | :--- |
| **Comportamento** | Casos de uso preservados após a troca (%); no cenário estruturado, conformidade ao esquema JSON estrito e tratamento de `refusal` | Primária | Execução da suíte comum de equivalência |
| **Alteração no código** | Arquivos, módulos e linhas alterados — decompostos em: (a) **código de negócio** vs. **código da camada/adaptador**, e (b) **LOC modificados/removidos** vs. **LOC adicionados** | Primária | `git diff --numstat` + contagem de linhas lógicas via `cloc`/`scc` |
| **Impacto estrutural** | Componentes ou interfaces afetados | Primária | Inspeção estrutural do diff mapeado ao diagrama C4 |
| **Dependência** | Referências diretas ao SDK do provedor e, na Versão H, parâmetros ou restrições próprias de provedor no código de negócio | Primária | Script de análise sintática (`ast` em Python) + revisão auditável |
| **Testes** | Testes alterados ou quebrados na troca | Primária | `git diff` da pasta de testes + relatório da suíte |
| **Custo inicial** | Arquivos, linhas lógicas e componentes da implementação inicial da Versão H (aplicação + *harness*) frente à Versão D | Secundária | `cloc`/`scc` ao fim das Atividades 5 e 6 |
| **Esforço** | Tempo de implementação da substituição | Secundária | Cronometrado por terceiro se disponível; **fallback (A10):** auto-cronometragem em sessão dedicada e ininterrupta com carimbo explícito de início/fim |

---

## 6. Análise e regra de decisão (Atividade 8 e Condição 1 da Atividade 13)

- Análise descritiva (uma troca por par versão/cenário): diferenças absolutas e relativas entre H e D em cada cenário; comparação da economia por troca frente ao custo inicial de construção da camada (amortização em número de trocas); preservação ou erosão do ganho no cenário de saídas estruturadas.
- **Condição 1 (Substituição):** por cenário, a Versão H atende à condição de substituição se e somente se preservar **100%** dos casos de uso na suíte de equivalência **e** reduzir em **≥ 50%** tanto os **arquivos alterados** quanto os **pontos de dependência direta ao provedor no código de negócio** frente à Versão D.
