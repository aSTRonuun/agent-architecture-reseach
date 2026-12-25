# Especificação de Pesquisa — TCC II (Contrato Congelado do TCC I)

> **Fonte única de verdade operacional**, extraída diretamente da versão final entregue do TCC I (`tcc1-final` / commit `1198a18`: `documento.tex`, `2-textuais/1-introducao.tex`, `2-textuais/2-fundamentacao-teorica.tex`, `2-textuais/3-metodologia.tex` e `3-pos-textuais/apendices/`). Substitui o plano anterior `TCC_minimal_v5.md`.

- **Autor:** Vitor Manoel Alves da Silva (Engenharia de Software — UFC, Campus de Quixadá)
- **Orientador previsto:** Prof. Dr. Sidarta Carvalho *(confirmação formal e banca pendentes em `tracker.md`)*
- **Título oficial:** *Projeto e avaliação experimental de uma camada arquitetural (harness) para integração de modelos de IA em aplicações web: custo de substituição do provedor e custo energético*
- **Separação de repositórios:**
  - **Monografia e planejamento:** este repositório (`agent-architecture-reseach`: LaTeX + `context/` + figuras/dados finais).
  - **Artefato e experimentos:** repositório separado dedicado (biblioteca do *harness*, aplicação *web* nas versões H e D, suíte de equivalência e scripts dos *benchmarks*).

---

## 1. Definição operacional, problema e hipótese

- **Definição operacional de *harness*:** camada arquitetural intermediária entre a aplicação *web* e o provedor de IA que abstrai e centraliza a comunicação com modelos e agentes, mantendo o código de negócio isolado dos SDKs dos provedores. Não implementa regras de negócio, interface com o usuário nem treinamento de modelos.
- **Custo de substituição do provedor:** esforço de alteração de código necessário para trocar de fornecedor preservando o comportamento da aplicação (extensão das mudanças, pontos de dependência ao SDK e casos de uso preservados).
- **Questão de pesquisa:** *Uma camada arquitetural intermediária entre aplicação web e provedor de IA reduz o custo de substituição do provedor, e qual é o seu custo energético?*
- **Hipótese inicial:** a camada reduz o custo de substituição sem impor sobrecarga energética relevante — operacionalizada como não inferioridade na GPU dentro de uma margem pré-registrada, somada a um limite superior para a CPU da máquina cliente. A primeira parte usa comparação descritiva de trocas únicas por cenário; a segunda, teste estatístico pareado de não inferioridade. Resultados contrários ou nulos são igualmente válidos.

---

## 2. Objetivos (fiéis a `2-textuais/1-introducao.tex`)

### Objetivo geral
Projetar e avaliar experimentalmente uma camada arquitetural intermediária (*harness*) entre aplicações *web* e provedores de modelos de IA, confrontando o custo de substituição do provedor com o custo energético da camada, em comparação com a integração direta ao provedor.

### Objetivos específicos
1. **OE1:** projetar uma camada de *harness* para a integração de modelos de IA em aplicações *web*, delimitando suas responsabilidades a partir de padrões arquiteturais publicados e fontes técnicas complementares;
2. **OE2:** implementar duas versões funcionalmente equivalentes de uma mesma aplicação *web*, uma com a camada de *harness* (**Versão H**) e outra com integração direta ao provedor (**Versão D**), verificando a equivalência por meio de testes comuns às duas;
3. **OE3:** quantificar o custo de substituição do provedor de IA em uma aplicação *web* com e sem a camada de *harness*, registrando também o custo inicial de construção da camada;
4. **OE4:** avaliar o efeito energético da interposição da camada de *harness* na execução de requisições simples e agênticas a um modelo de IA, medindo a energia de inferência na GPU e estimando por limite superior o custo direto na máquina da aplicação;
5. **OE5:** determinar, para requisições simples e agênticas, se a redução do custo de substituição proporcionada pela camada de *harness* justifica o seu efeito energético, segundo um critério de decisão definido antes da coleta de dados.

---

## 3. Recorte experimental e arquitetura do MVP do *harness*

### Recorte (B1 + B2)
Avaliam-se duas dimensões que formam um *trade-off* fechado: **custo de substituição do provedor (*Benchmark* 1)** e **custo energético (*Benchmark* 2)**. Gestão de estado/histórico, tratamento de falhas (*retry*) e registro estruturado de eventos são implementados nas duas versões por exigência experimental, mas seus atributos (resiliência, auditabilidade) ficam fora da avaliação. Sistemas multiagente, *fine-tuning*, MCP/A2A, *Circuit Breaker*, compensação semântica (*SagaLLM*), *guardrails* e estudo de usabilidade ficam fora do escopo.

### Cinco componentes do produto mínimo (Atividade 3)
Baseados no mapeamento parcial contra Liu et al. (2025) (`qua:harness-liu` e `ap:delimitacao`), complementado por Issarny et al. (2007), Chang et al. (2025), Mendonça et al. (2020)/Sedghpour et al. (2022)/Aderaldo et al. (2025) e OpenTelemetry:

| # | Componente do MVP | Papel no estudo |
| :---: | :--- | :--- |
| 1 | Interface abstrata e adaptadores por provedor (3 adaptadores ao final: Anthropic, OpenAI e servidor auto-hospedado) | Objeto do *Benchmark* 1 |
| 2 | Ciclo de ferramentas (2–3 determinísticas) e histórico de mensagens | Carga de trabalho do nível 2 (agêntico) do *Benchmark* 2 |
| 3 | Normalização de requisições e respostas | Pré-requisito de comparabilidade na troca do *Benchmark* 1 |
| 4 | Política de nova tentativa (*retry*) para falhas transitórias de transporte/protocolo (*Circuit Breaker* fica fora do MVP) | Evita contaminação de medições por falhas de rede (documentado via ADR, não medido) |
| 5 | Registro estruturado de eventos (`TraceId`, `SpanId`, carimbo de tempo) | Correlaciona requisições às janelas de telemetria e apoia verificação comportamental (documentado via ADR, não medido) |

---

## 4. Modelos, aplicação candidata e pilha tecnológica

| Elemento | Definição fechada / candidata no TCC I | Status |
| :--- | :--- | :--- |
| **Aplicação *web* (candidata)** | Consulta e síntese de pesquisas acadêmicas da instituição, com ~3 pontos de chamada ao modelo no código de negócio e ~3 ferramentas determinísticas (busca no acervo, recuperação de metadados/resumo, filtragem por ano ou curso), sem dados sensíveis | Confirmar na Atividade 1 |
| **Provedores do B1** | **Anthropic (`claude-haiku-5-5` / Claude Haiku 5.5)** e **OpenAI (`gpt-6-luna` / GPT-6 Luna)** — faixas econômicas com suporte a ferramentas e saídas estruturadas | Fechado (confirmar API OpenAI e orçamento na Atividade 4) |
| **Recurso específico do B1** | **Saídas estruturadas com esquema estrito** (Anthropic `output_config.format` vs. OpenAI `response_format` com `json_schema`, `strict: true`, `additionalProperties: false` e tratamento de `refusal`) | Fechado (validar esquemas nas Atividades 1–4) |
| **Modelo do B2 (auto-hospedado)** | **Qwen3.6 27B (`qwen3.6:27b`)** em GPU única NVIDIA H100 no servidor institucional, com modo de raciocínio desligado (`think: false`); fallback: `gpt-oss:20b` (ou faixa 7B–14B) | Fechado (congelar quantização e *digest* na Atividade 2/9) |
| **Pilha de implementação (candidata)** | **Python + FastAPI** (alternativa: TypeScript/Node.js), SDKs oficiais Anthropic e OpenAI | Confirmar e congelar na Atividade 2 |
| **Servidor de inferência (candidato)** | **vLLM** na H100 (alternativa: Ollama), expondo API HTTP compatível com OpenAI (no B2, a Versão D usa o SDK da OpenAI apontado para o servidor) | Confirmar e congelar na Atividade 2 |
| **Telemetria e estatística** | **`pynvml`** (NVML) + **`scipy`/`numpy`**; extração B1 via **`git diff`**, **`cloc`/`scc`** e **`ast`** (Python) | Confirmar na Atividade 2/4 |
| **Estação cliente (aplicação + *harness*)** | **Mac com processador Apple M1** (potência máxima documentada de CPU na faixa de 20 W a 39 W), acessando o servidor institucional pela rede | Fechado (fixar variante/potência máxima na Atividade 2) |

---

## 5. Fronteira energética, critério de decisão pré-registrado e contingência

### Fronteira energética (*Benchmark* 2)
- **GPU (servidor institucional):** medida diretamente pela diferença do contador acumulado de energia da NVML (`nvmlDeviceGetTotalEnergyConsumption`), descontada a energia ociosa proporcional ao intervalo. Leituras instantâneas a 100 ms (`nvmlDeviceGetPowerUsage`) ficam como métricas secundárias/diagnósticas para separar efeito de potência e efeito de duração.
- **CPU (máquina cliente Apple M1):** não é medida por RAPL (ausente na arquitetura ARM do Apple M1); é estimada por **limite superior conservador** (`cota_CPU = Δt_local × P_max_M1`), descontada a espera pela rede/servidor.
- **Métrica contextual:** carbono estimado (gCO$_2$e) a partir da energia líquida na GPU (kWh) e do fator médio oficial do SIN publicado pelo MCTI.

### Critério de decisão pré-registrado ("compensa") — Atividades 4 e 13
Avaliado separadamente para cada um dos **4 pares** *(nível de requisição: simples ou agêntica × cenário do B1: comum ou saídas estruturadas)*, usando a medição energética do cenário comum como aproximação explícita para o cenário estruturado. A camada compensa pelo desacoplamento **se e somente se** atender simultaneamente às duas condições:

1. **Condição 1 — Substituição (*Benchmark* 1):**
   - Versão H preserva **100%** dos casos de uso na suíte de equivalência após a troca (incluindo conformidade ao esquema JSON estrito e tratamento de `refusal` no cenário estruturado); **e**
   - Redução **≥ 50%** tanto nos **arquivos alterados** quanto nos **pontos de dependência direta ao provedor no código de negócio** frente à Versão D. *(Obs.: registrar também a redução em linhas modificadas/adicionadas e confrontar o ganho marginal com o custo inicial de construção da camada na análise descritiva.)*
2. **Condição 2 — Energia (*Benchmark* 2):**
   - Versão H é aprovada no **teste unilateral de não inferioridade na GPU** ($\alpha = 0{,}05$, teste unilateral dos postos sinalizados de Wilcoxon sobre pares intercalados por bloco de sessão, margem prática $\Delta_0 = 5\%$, com correção de Holm-Bonferroni nas 4 comparações primárias: 2 métricas primárias × 2 níveis); **e**
   - A soma do limite superior do intervalo de confiança unilateral de 95% na GPU (Hodges-Lehmann ou *bootstrap* pareado por bloco) com a cota superior de custo direto na CPU não ultrapassa **5%** da energia média da Versão D:
     $$\frac{\mathrm{IC}_{95\%,\mathrm{sup}}(\Delta E_{\mathrm{GPU}}) + \mathrm{cota\_CPU}}{\bar{E}_D} \le 5\%$$

### Contingência energética em duas etapas (Atividade 10)
O antigo plano B de recuperação de falhas (B3) foi **removido** no TCC I (PR #16). Caso o orçamento de horas calculado no piloto (Atividade 9) exceda as janelas exclusivas de GPU disponíveis até maio/2027, aplica-se contingência estritamente energética que preserva título, problema e todos os 5 OEs:
1. **Etapa 1:** migrar para modelo aberto menor com suporte a ferramentas no mesmo servidor (a começar por `gpt-oss 20B` ou faixa de 7B a 14B);
2. **Etapa 2:** reduzir o teto de `max_tokens` no protocolo congelado para encurtar duração e variância das execuções.

---

## 6. Cronograma oficial das 13 atividades (Quadro `qua:cronograma`, Nov/2026–Jun/2027)

> **Regra da monografia (`3-metodologia.tex`):** os nomes das 13 atividades devem permanecer idênticos entre os títulos das subseções do Cap. 4, a Figura `fig:fluxo-atividades` e o Quadro `qua:cronograma`.

| # | Atividade | Período previsto | OE atendido |
| :---: | :--- | :---: | :---: |
| 1 | Selecionar a aplicação *web* e o caso de uso | Dez/2026 – Jan/2027 | Preparação |
| 2 | Selecionar as tecnologias de implementação e de inferência | Dez/2026 – Jan/2027 | Preparação |
| 3 | Projetar a arquitetura do *harness* | Jan/2027 | OE1 |
| 4 | Planejar os experimentos e o critério de decisão | Jan – Fev/2027 | OE5 (e protocolos B1/B2) |
| 5 | Implementar o *harness* e a Versão H | Fev – Mar/2027 | OE2 |
| 6 | Implementar a Versão D e a suíte de equivalência | Mar/2027 | OE2 |
| 7 | Executar a troca de provedor (*Benchmark* 1) | Abr/2027 | OE3 |
| 8 | Consolidar e analisar os dados do *Benchmark* 1 | Abr – Mai/2027 | OE3 |
| 9 | Executar o piloto instrumentado | Mar/2027 | OE4 |
| 10 | Verificar o orçamento de horas de GPU | Mar – Abr/2027 | OE4 |
| 11 | Executar a coleta energética (*Benchmark* 2) | Abr – Mai/2027 | OE4 |
| 12 | Consolidar e analisar os dados do *Benchmark* 2 | Mai – Jun/2027 | OE4 |
| 13 | Confrontar os resultados dos dois *benchmarks* | Jun/2027 | OE5 |

Marcos paralelos de redação: **Escrita da monografia** (Jan–Jun/2027), **Revisão final** (Jun/2027) e **Defesa do trabalho final** (Jun/2027).
