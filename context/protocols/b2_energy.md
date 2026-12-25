# Protocolo Pré-Registrado — Benchmark 2: Custo Energético e Piloto na H100

> **Status:** `RASCUNHO (pré-congelamento — concluir na Atividade 4 e calibrar n/M no piloto da Atividade 9)`
> **Data de congelamento (protocolo base):** `[PREENCHER NA ATIVIDADE 4]`
> **Commit de congelamento (este repo):** `[PREENCHER HASH]`
> **Commit de congelamento (repo experimental):** `[PREENCHER HASH]`
> **Pós-piloto (n, M, orçamento GPU):** `[PREENCHER NA ATIVIDADE 9]`

Baseado em `2-textuais/2-fundamentacao-teorica.tex` (Seções 3.5 e 3.6), `2-textuais/3-metodologia.tex` (Atividades 2, 4, 9, 10, 11 e 12; Quadro 4.2) e nas decisões herdadas A11, A13–A19, A21–A23 e A29. Reaproveita e adapta o protocolo de Barros et al. (2026) a janelas exclusivas de GPU.

---

## 1. Arranjo de hardware, fronteira energética e congelamento (A11, A29)

- **Servidor de inferência (institucional):** GPU única **NVIDIA H100** em janela de uso exclusivo, executando o modelo aberto **Qwen3.6 27B** (`qwen3.6:27b`) via **vLLM** (alternativa: Ollama) com interface HTTP compatível com OpenAI. Na Versão D, a aplicação utiliza o SDK oficial da OpenAI apontado para o servidor institucional.
- **Máquina cliente:** **Mac Apple M1** executando a aplicação *web* (Versão H com *harness* ou Versão D), comunicando-se com o servidor pela rede.
- **Fronteira de medição:**
  - **GPU (medida):** energia líquida da inferência na H100 via contador acumulado da NVML (`nvmlDeviceGetTotalEnergyConsumption`, em mJ → J), descontada a energia ociosa proporcional à duração do intervalo.
  - **CPU cliente (estimada por limite superior):** `cota_CPU = Δt_local × P_max_M1`, onde `Δt_local` é a diferença no tempo de processamento na máquina cliente (descontada a espera pela resposta do servidor) e `P_max_M1` é a potência máxima documentada da CPU da variante exata do Apple M1 (faixa de 20 W a 39 W). Não há RAPL por arquitetura ARM.
- **Congelamento obrigatório (preencher na Atividade 2/9 e manter imutável durante todas as sessões):**
  - [ ] Modelo, quantização e *digest*/hash exato: `[PREENCHER]`
  - [ ] Motor de inferência e versão (vLLM/Ollama): `[PREENCHER]`
  - [ ] Versão do driver NVIDIA, CUDA, firmware da H100 e `pynvml`: `[PREENCHER]`
  - [ ] Variante exata do Apple M1 e valor fixo de `P_max_M1` (W): `[PREENCHER]`
  - [ ] Método de sincronização / medição do desvio de relógios entre cliente e servidor: `[PREENCHER]`
  - [ ] Fator médio de emissão do SIN (MCTI, ano/fonte exatos) para gCO$_2$e: `[PREENCHER]`

---

## 2. Matriz experimental, carga de trabalho e determinismo operacional (A13, A19)

### Matriz 2 × 2 (4 células — apenas cenário comum)
| Nível de carga | Versão D (direta) | Versão H (*harness*) |
| :--- | :---: | :---: |
| **Nível 1 — Requisição simples** (*single-shot*, sem chamada de ferramenta) | Célula 1 | Célula 2 |
| **Nível 2 — Requisição agêntica** (ciclo de 2 chamadas de ferramenta determinísticas) | Célula 3 | Célula 4 |

- **Unidade de análise:** a **requisição completa** (incluindo todo o ciclo de ferramentas no Nível 2).
- **Conjunto de consultas:** fixar **5 a 10 consultas** representativas por nível na Atividade 4, idênticas entre H e D.
- **Determinismo operacional (A13):**
  - Parâmetros fixos e idênticos em H e D: `temperature = 0`, `seed` fixa, `max_tokens` fixo, `think: false` (desligar modo de raciocínio no Qwen3.6 27B), *prompts* e esquemas de ferramentas idênticos.
  - Como kernels de GPU e *batching* introduzem variação residual mesmo com `temperature = 0` e `seed` fixa, a variação residual será medida no piloto; **não** se assume igualdade textual bit a bit.
- **Gate de contagem de *tool calls* e taxa de descarte (Nível 2):**
  - Registrar o número de chamadas de ferramenta em cada execução. Execuções cujo número de chamadas divergir do esperado (2 chamadas) são descartadas para evitar misturar *overhead* por passo com comprimento de loop.
  - **Obrigatório (controle de viés de seleção pós-tratamento):** registrar e reportar a **taxa de descarte separadamente para H e para D** em cada sessão. Divergência relevante entre versões invalida ou sinaliza explicitamente o nível afetado.

---

## 3. Métricas (Quadro 4.2)

| Dimensão | Métrica | Papel | Coleta / cálculo |
| :--- | :--- | :---: | :--- |
| **Energia por requisição** | Joules líquidos por requisição (J/req) | **Primária** *(teste de hipótese)* | Diferença de `nvmlDeviceGetTotalEnergyConsumption` menos `P_idle × Δt` |
| **Energia por *token*** | Joules líquidos por *token* de saída (J/token) | **Primária** *(teste de hipótese)* | Energia líquida da requisição dividida pelo total de *tokens* de saída |
| **Potência da GPU** | Potência média e de pico (W) | Secundária / diagnóstica | Amostragem `nvmlDeviceGetPowerUsage` a 100 ms (separa efeito de potência vs. efeito de duração) |
| **Latência** | Percentis $p50$, $p95$, $p99$ (ms/s) | Secundária / descritiva | Carimbo de tempo fim a fim por requisição |
| **Tempo de processamento local** | Duração local descontada a espera pelo servidor (ms) | Secundária *(alimenta cota CPU)* | Instrumentação local em H e D (`Δt_local`) |
| **Utilização da GPU** | Percentual médio de utilização (%) | Secundária / diagnóstica | NVML (`nvmlDeviceGetUtilizationRates`) |
| **Carbono estimado** | gCO$_2$e por requisição / lote | Secundária / contextual | Energia líquida GPU (kWh) × fator médio oficial do SIN (MCTI) |

---

## 4. Piloto instrumentado e orçamento de GPU (Atividades 9 e 10 — A14, A22, A23)

Em uma janela curta de uso exclusivo na H100, executar poucas repetições pareadas (H e D) nos dois níveis para:
1. **Validar instrumentação:** verificar consistência entre `nvmlDeviceGetTotalEnergyConsumption` e a integração de `nvmlDeviceGetPowerUsage` (100 ms), bem como a correlação temporal entre cliente (Mac M1) e servidor (H100).
2. **Medir parâmetros operacionais:** tempo médio por requisição em cada nível, tempo de estabilização térmica, variação residual de saída, tempo local no M1 (`Δt_local`) e variância pareada intra-sessão.
3. **Teste de sensibilidade / efeito piso (A22) e lote M (A14):** verificar no Nível 1 se a resolução da NVML consegue distinguir o sinal H − D frente à banda de ruído. Se houver efeito piso, adotar a unidade amostral pré-especificada de **lote de $M$ requisições sequenciais**, calibrando $M$ no próprio piloto.
4. **Confirmar modelo na suíte agêntica:** confirmar aprovação do Qwen3.6 27B na suíte de equivalência do Nível 2; em caso de falha, acionar o substituto previsto (`gpt-oss:20b`).
5. **Dimensionar amostra ($n$) e orçamento de horas:** calcular por simulação/*bootstrap* sobre a variância pareada do piloto o número de pares por nível necessário para **poder estatístico $\ge 80\%$** ($\alpha = 0{,}05$, margem $\Delta_0 = 5\%$) e converter em horas totais de GPU.

### Gate de orçamento e contingência (Atividade 10 — A23)
- Comparar a **taxa projetada de acesso exclusivo** (horas/semana efetivamente disponíveis até maio/2027) contra o orçamento de horas calculado no piloto (evitando comparar apenas horas acumuladas com necessidade futura).
- Se houver folga: prosseguir com Qwen3.6 27B.
- Se houver déficit: ativar **contingência energética em duas etapas**:
  1. **Etapa 1:** migrar para modelo aberto menor com suporte a ferramentas no mesmo servidor (`gpt-oss 20B` ou faixa 7B–14B);
  2. **Etapa 2:** reduzir o teto de `max_tokens` no protocolo congelado.

---

## 5. Roteiro padronizado por sessão de coleta (Atividade 11)

Cada sessão exclusiva na H100 deve seguir exatamente esta sequência:
1. **Verificação de exclusividade:** executar `nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv` antes e depois da sessão. **Qualquer sessão com processos concorrentes é descartada** (ou declarada como amostra degradada e excluída da análise primária).
2. **Registro de metadados da sessão:** data/hora, driver/firmware, versão/digest do modelo, temperatura ambiente aproximada e desvio de relógios cliente–servidor.
3. **Verificação simétrica da equivalência funcional (A19):** executar a suíte comum de equivalência em H e D antes da coleta.
4. **Baseline de ociosidade:** coletar potência ociosa (`P_idle`) com o modelo carregado em repouso por janela fixa pré-definida.
5. **Estabilização térmica (*warm-up*):** executar bateria de aquecimento pelo tempo calibrado no piloto antes de gravar medições válidas.
6. **Execução pareada intercalada por bloco:** executar pares (H, D) intercalados em **ordem aleatorizada** (H→D ou D→H sorteada por par) dentro da mesma sessão para controlar deriva térmica, estado de cache KV e variação de rede.
7. **Checagem pós-sessão:** salvar dados brutos imutáveis, conferir exclusividade final e registrar taxa de descarte por versão no Nível 2.

---

## 6. Protocolo estatístico e regra de decisão (Atividade 12 — A15–A18, A21)

1. **Gating simétrico de qualidade:** verificar primeiro, de forma simétrica, a taxa de sucesso na suíte de equivalência e a taxa de descarte agêntica entre H e D. Economia obtida com degradação funcional ou descarte assimétrico invalida a comparação daquele nível.
2. **Teste formal de não inferioridade (pareado por bloco de sessão):**
   - Aplicado às **4 comparações primárias** (2 métricas primárias: J/req e J/token × 2 níveis: simples e agêntico).
   - **Teste:** teste unilateral dos postos sinalizados de **Wilcoxon** ($\alpha = 0{,}05$) frente à margem prática pré-registrada **$\Delta_0 = 5\%$** da energia média da Versão D (Wellek, 2010).
   - **Intervalo de confiança:** IC unilateral de 95% pelo estimador de **Hodges-Lehmann** (1963) ou *bootstrap* pareado por bloco.
   - **Tamanho de efeito:** **delta de Cliff** (Cliff, 1993; escala de Romano et al., 2006: $|\delta| < 0{,}147$ desprezível) + deslocamento relativo mediano.
   - **Correção de multiplicidade:** **Holm-Bonferroni** (1979) aplicada exclusivamente às 4 comparações primárias.
3. **Diagnósticos obrigatórios:**
   - Reportar **potência média e duração separadamente** (efeito de potência vs. efeito de duração).
   - Reportar **variância intra-sessão separada da variância inter-sessão**.
   - Reportar todas as métricas secundárias (latência $p50$/$p95$/$p99$, utilização GPU, carbono gCO$_2$e) de forma descritiva com intervalos de confiança *bootstrap*.
4. **Condição 2 (Energia — Atividade 13):** aprovada por nível se e somente se o teste unilateral de não inferioridade na GPU for aprovado ($\alpha = 0{,}05$, após Holm-Bonferroni) **e**
   $$\frac{\mathrm{IC}_{95\%,\mathrm{sup}}(\Delta E_{\mathrm{GPU}}) + \mathrm{cota\_CPU}}{\bar{E}_D} \le 5\%$$
