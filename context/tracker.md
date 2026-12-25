# Tracker Vivo — TCC II

> **Ponto de entrada de cada sessão de trabalho.** Acompanha as 13 atividades do cronograma (Dez/2026–Jun/2027), as pendências herdadas do TCC I e as pendências ativas da monografia LaTeX.
> **Última atualização:** 22/12/2026 — preparação do TCC II concluída em `prep-tcc2` (tag `tcc1-final`, reestruturação de `context/`, remoção de `entregas/`, evolução para `revisor-tcc2`, limpeza dos exemplos do template `ufctex` e atualização de `README.md`/`Makefile`).

---

## 1. Cronograma executivo das 13 atividades (Quadro `qua:cronograma`)

| # | Atividade | Prazo | Status | Dependência / protocolo |
| :---: | :--- | :---: | :---: | :--- |
| 1 | Selecionar a aplicação *web* e o caso de uso | Dez/2026 – Jan/2027 | `pendente` | Confirmar aplicação candidata, 3 ferramentas e esquema JSON estrito |
| 2 | Selecionar as tecnologias de implementação e de inferência | Dez/2026 – Jan/2027 | `pendente` | Congelar Python/FastAPI, vLLM, Qwen3.6 27B (*digest*), M1 `P_max`, desvio de relógios |
| 3 | Projetar a arquitetura do *harness* | Jan/2027 | `pendente` | C4 (contexto/contêineres/componentes) + ADRs (`decisions.md` §3 → `apendice-a.tex`) |
| 4 | Planejar os experimentos e o critério de decisão | Jan – Fev/2027 | `pendente` | Congelar via commit `protocols/b1_substitution.md` e `protocols/b2_energy.md` |
| 5 | Implementar o *harness* e a Versão H | Fev – Mar/2027 | `pendente` | Repositório experimental; isolar adaptador vLLM; registrar custo inicial |
| 6 | Implementar a Versão D e a suíte de equivalência | Mar/2027 | `pendente` | Registrar custo inicial; **revisão independente de D**; suíte comum 100% verde |
| 7 | Executar a troca de provedor (*Benchmark* 1) | Abr/2027 | `pendente` | 4 trocas em ramos isolados conforme `protocols/b1_substitution.md` |
| 8 | Consolidar e analisar os dados do *Benchmark* 1 | Abr – Mai/2027 | `pendente` | Extração `git diff`/`cloc`/`ast`, custo inicial vs. troca, Condição 1 |
| 9 | Executar o piloto instrumentado | Mar/2027 | `pendente` | Janela exclusiva H100; validar NVML, efeito piso (A22), lote M (A14), calcular $n$ e horas |
| 10 | Verificar o orçamento de horas de GPU | Mar – Abr/2027 | `pendente` | Taxa projetada (A23); decidir Qwen3.6 27B vs. contingência energética em 2 etapas |
| 11 | Executar a coleta energética (*Benchmark* 2) | Abr – Mai/2027 | `pendente` | Sessões exclusivas congeladas, pares intercalados, taxa de descarte registrada |
| 12 | Consolidar e analisar os dados do *Benchmark* 2 | Mai – Jun/2027 | `pendente` | Wilcoxon pareado, Hodges-Lehmann, Holm-Bonferroni (4 primárias), Cliff's delta, cota CPU |
| 13 | Confrontar os resultados dos dois *benchmarks* | Jun/2027 | `pendente` | Aplicar critério 50%/5% nos 4 pares *(nível × cenário)* e redigir Cap. 5/6 |

---

## 2. Pendências herdadas do TCC I e preparação imediata

Itens migrados de `action_log.md` e `entregas/avaliacao-senior/resumo-revisao-e-decisoes-v1.md` para garantir zero perda de rastreabilidade:

### Prioridade alta (desbloqueiam início técnico do TCC II)
- [ ] **[A03 + Parecer Sênior #1] Validação formal com o orientador e confirmação da banca:** confirmar orientador/banca e alinhar as mudanças substantivas incorporadas no PR #16 — (a) saídas estruturadas estritas no lugar de *prompt caching*, (b) remoção do 3º *benchmark* (B3) em favor do plano B energético, (c) limiares pré-registrados ($\ge 50\%$ no código de negócio e $\le 5\%$ energético combinado) e (d) revisão independente da Versão D (definir quem revisará).
- [ ] **[Infraestrutura] Criar o repositório dedicado para o código experimental:** inicializar repositório separado para o *harness*, aplicação *web* (H e D), suíte de equivalência e scripts de coleta/análise; registrar URL e convenção de tags/branches em `context/README.md`.
- [ ] **[Parecer Sênior #3 + A29] Checagem antecipada da infraestrutura de GPU (antes de mar/2027):** confirmar junto ao servidor institucional a disponibilidade de janelas exclusivas na H100, a pilha de inferência (vLLM vs. Ollama), a quantização/*digest* do `qwen3.6:27b` e quais modelos menores com *tool calling* (`gpt-oss 20B` ou faixa 7B–14B) estão hospedados para eventual contingência da Atividade 10.
- [ ] **[A04 + A31] Validação prática das APIs comerciais e orçamento do B1:** confirmar API oficial da OpenAI (`Responses` vs. `Chat Completions`), fixar `reasoning_effort`, validar o comportamento de saídas estruturadas estritas e `refusal` em `gpt-6-luna` e `claude-haiku-5-5`, e estimar o orçamento máximo de API antes da Atividade 4.

### Prioridade média (revisão bibliográfica e acabamento metodológico)
- [ ] **[Parecer Sênior #2] Leitura integral de `matinpour2026`:** acessar o texto completo de Matinpour et al. (2026) via Portal CAPES, salvar em `context/papers/`, atualizar as marcações `"Não (resumo)"` em `2-textuais/trabalhos-relacionados.tex` (texto e Quadro 2.1) e `3-pos-textuais/apendices/apendice-busca.tex`, e confirmar ausência de ameaça oculta à lacuna. *(Morais et al., 2026 já foi lido na íntegra em `context/papers/3843778.3844518.pdf`.)*
- [ ] **[A06] Padronizar autoria de R7 (`barros2026`, SEMISH/CSBC 2026):** confirmar com a norma adotada pelo curso se a entrada na lista de referências deve ser `SILVA, V. M. A. da` (ABNT NBR 6023 usual) ou `DA SILVA, V. M. A.` (CrossRef).
- [ ] **[A28 — D5b/D5c] Revisão final do mapeamento de Liu et al. (2025):** conferir se o parágrafo sobre `liu2025` e o OE1 em `2-textuais/1-introducao.tex` precisam de ajuste fino após D5a(i) e validar com o orientador os graus atribuídos no Quadro `qua:harness-liu`. *(D5c sobre `consolidated_references.md` e `TCC_minimal_v5.md` foi encerrado pela remoção desses arquivos.)*
- [ ] **[A24 — opcional] Leitura direta de fontes secundárias/não lidas na íntegra:** caso exigido pelo orientador ou banca, consultar o texto oficial da **ISO/IEC 25010:2023** (`iso25010`, atualmente ancorada por duas fontes secundárias concordantes) e os textos integrais de Issarny et al. (2007) e Lu et al. (2023a).

### Itens encerrados como não aplicáveis (registro mínimo)
- [x] **[A25] AGENT 2026 (DOI `10.1145/3786167`):** encerrado como **não aplicável** — o volume não é citado na monografia. Reabrir apenas se algum artigo específico do workshop vier a ser citado no TCC II.

---

## 3. Pendências ativas na monografia LaTeX (para o TCC II)

- [ ] **`2-textuais/4-resultados.tex` (linha 8 — `\pendencia{Após a coleta.}`):** redigir resultados do *Benchmark* 1, resultados do *Benchmark* 2 por nível (incluindo gráficos em `figuras/`, intervalos de confiança, tamanhos de efeito e decomposição potência vs. duração) e síntese do confronto (Atividade 13).
- [ ] **`2-textuais/5-conclusao.tex` (linha 8 — `\pendencia{Redigir por último.}`):** redigir contribuições, limitações e trabalhos futuros; **converter e atualizar o bloco comentado de ameaças à validade (linhas 10–83, taxonomia de Wohlin et al.)** com o que efetivamente ocorrer na coleta.
- [ ] **`3-pos-textuais/apendices/apendice-a.tex` (linha 5 — `\pendencia{Incluir os ADRs...}`):** incorporar os ADRs produzidos na Atividade 3 (`decisions.md` §3).
- [ ] **`1-pre-textuais/resumo.tex` e `1-pre-textuais/abstract.tex`:** reescrever após concluir o Cap. 5 com resultados e conclusões (150–500 palavras, NBR 6028).
- [ ] **`1-pre-textuais/agradecimentos.tex` (`\pendencia`):** redigir os agradecimentos finais (mantendo o crédito ao template `ufctex`) e descomentar `\imprimiragradecimentos{1-pre-textuais/agradecimentos}` em `documento.tex` na versão final do TCC II.
- [ ] **`documento.tex` e `2-textuais/3-metodologia.tex`:** na versão final do TCC II, trocar `\entregaparcialtrue` → `\entregaparcialfalse`, atualizar `\data{2026}` → `2027`, preencher banca/folha de aprovação, ajustar tempos verbais da Metodologia (futuro → passado) e incluir ficha catalográfica oficial da Biblioteca da UFC no depósito final.
- [ ] **[A26 + Parecer Sênior #4] Nota de redação e conferência visual final:** garantir que nenhum meta-comentário ou pendência de planejamento vaze para a prosa final e realizar inspeção visual completa do PDF compilado (quebras de página, quadros, figuras e referências).
