# Critérios de Referência — Revisão de Monografia Completa (TCC II)

Rubrica evoluída para monografia completa de **TCC II** em Computação / Engenharia de Software (UFC Campus de Quixadá), preservando o rigor estrutural de Pinheiro e Bezerra (2014) para os elementos de projeto e incorporando os critérios exigidos na entrega final: execução metodológica e reprodutibilidade, resultados empíricos e análise estatística, ameaças à validade segundo Wohlin et al. (2024), conclusão, formatação ABNT/`ufctex` e prontidão para banca.

**Escala total:** 10,00 pontos (10 partes, 28 critérios) + **Coerência Interna** (eliminatório).

Conteúdo: 1 Título, Resumo/Abstract e Introdução · 2 Objetivos · 3 Trabalhos Relacionados · 4 Fundamentação Teórica · 5 Metodologia Executada e Reprodutibilidade · 6 Resultados e Discussão · 7 Ameaças à Validade e Limitações · 8 Conclusão e Trabalhos Futuros · 9 Formatação ABNT/`ufctex`, Texto e Referências · 10 Prontidão para Defesa Final · Coerência Interna (Eliminatório).

---

## 1. Título, Resumo/Abstract e Introdução (1,00 — 4 × 0,25)

**1.1 Título (0,25).** Deixa claro o que foi feito, o objeto e o campo de aplicação, sem prometer mais do que a monografia efetivamente entrega.
- *Verificar:* ação/objeto + domínio + aderência ao escopo final executado (inclusive se houve contingência).
- *Falhas comuns:* título amplo demais frente aos resultados reais; promessa de dimensões não avaliadas.

**1.2 Resumo e Abstract (0,25).** Resumo em português (NBR 6028, 150–500 palavras, parágrafo único) e *Abstract* fiel em inglês, ambos contendo contexto, problema, método executado, **principais resultados quantitativos/qualitativos** e conclusão.
- *Verificar:* ainda traz texto de pré-projeto no futuro ("permitirá verificar") sem números nem veredito final? As palavras-chave/keywords correspondem ao conteúdo?
- *Falhas comuns:* resumo não atualizado após o Cap. 5; divergência de números entre Resumo, Abstract e Resultados.

**1.3 Problema e lacuna (0,25).** Problema explícito, delimitado e sustentado por evidências verificáveis, com lacuna defensável frente à literatura.
- *Verificar:* questão de pesquisa clara; hipótese falseável (quando experimental); fontes válidas para afirmações factuais.
- *Falhas comuns:* afirmações de frequência sem fonte; lacuna exagerada ("ninguém nunca estudou").

**1.4 Público-alvo, justificativa e estrutura (0,25).** Público específico conectado à justificativa prática e científica, seguido de apresentação correta da estrutura final de capítulos (incluindo Resultados e Conclusão, não mais texto de entrega parcial).
- *Verificar:* se `1-introducao.tex` usa `\ifentregaparcial`, a versão compilada exibe o texto completo da monografia.

---

## 2. Objetivos (0,50 — 2 × 0,25)

**2.1 Objetivo geral (0,25).** Verbo claro, objeto, campo de aplicação e escopo compatível com o que foi efetivamente alcançado.
- *Falhas comuns:* objetivo geral ainda desalinhado de ajustes metodológicos feitos durante o TCC II.

**2.2 Objetivos específicos (0,25).** Vinculados ao geral, verificáveis (não meras técnicas de pesquisa) e **todos efetivamente cumpridos** nos resultados.
- *Verificar:* montar mapa `OE -> seção de Metodologia -> seção de Resultados -> conclusão`. Nenhum OE pode ficar sem evidência correspondente.

---

## 3. Trabalhos Relacionados (0,75 — 2 × 0,375)

**3.1 Contextualização, atualidade e comparação explícita (0,375).** Trabalhos acadêmicos recentes (referência ~5 anos, com critério declarado) comparados por semelhança e diferença verificáveis, culminando em quadro comparativo que inclui a proposta.
- *Verificar:* há trabalhos ainda marcados como `"lido apenas pelo resumo"` ou com pendências de leitura não resolvidas antes da versão final? Protocolo de busca documentado (ex.: `apendice-busca.tex`)?
- *Falhas comuns:* lista de resumos desconectados; células do quadro sem correspondência no texto; literatura desatualizada para tema recente.

**3.2 Posicionamento e confronto final com a literatura (0,375).** A diferença apontada nos trabalhos relacionados sustenta a lacuna e é retomada na discussão dos resultados (Cap. 5) para mostrar como os achados concordam, refinam ou contrastam com estudos anteriores.
- *Falhas comuns:* Cap. 2 totalmente isolado do Cap. 5 (trabalhos relacionados nunca mais mencionados na discussão).

---

## 4. Fundamentação Teórica (1,00 — 4 × 0,25)

**4.1 Cobertura de conceitos-chave (0,25).** Cobre todos os conceitos, métricas, testes estatísticos e artefatos usados na Metodologia e nos Resultados — sem conceitos órfãos.
- *Verificar:* todo teste, métrica ou instrumento que aparece nos Caps. 4 e 5 foi introduzido conceitualmente no Cap. 3?

**4.2 Qualidade, variedade e atualidade das fontes (0,25).** Predomínio de periódicos, conferências relevantes, livros e normas oficiais; documentação técnica e preprints explicitamente rotulados e sem sustentar afirmações centrais sozinhos.
- *Verificar:* contagens reais em `referencias.bib`; fontes verificáveis; eventuais normas secundárias (ex.: ISO) declaradas com transparência se não lidas diretamente.

**4.3 Encadeamento lógico e voz autoral (0,25).** Progressão conceitual coerente, sem aparência de colagem de fragmentos nem saltos terminológicos.
- *Regra:* nunca acusar plágio sem verificação; descrever problemas como "indício de composição por fragmentos" ou "transição abrupta".

**4.4 Escopo e vínculo com a pesquisa (0,25).** Cada seção explicita qual definição/variação foi adotada e como fundamenta decisões concretas do trabalho.

---

## 5. Metodologia Executada e Reprodutibilidade (1,50 — 4 × 0,375)

**5.1 Coerência com objetivos e tempo verbal no passado (0,375).** Cada etapa executada mapeia diretamente para os objetivos e está redigida no **passado** (o que foi feito), não mais como plano futuro de TCC I.
- *Verificar:* ausência de resquícios como *"será selecionado"*, *"pretende-se coletar"* ou cronograma futuro mantido indevidamente como plano pendente.

**5.2 Detalhamento e reprodutibilidade (0,375).** Ambiente de hardware/software, versões congeladas de dependências, drivers/firmware, modelos (quantização/*digest*), parâmetros operacionais, conjunto de consultas/casos de uso, link ou referência clara ao repositório do artefato e ADRs (ex.: `apendice-a.tex`).
- *Falhas comuns:* versões ausentes; ambiente descrito de forma genérica ("um servidor com GPU"); artefato não rastreável.

**5.3 Aderência a protocolos pré-registrados e transparência de desvios (0,375).** Comparação direta com `context/research_spec.md`, `context/decisions.md` e `context/protocols/` (quando presentes): os protocolos de B1 e B2 foram seguidos? Qualquer desvio, contingência (ex.: troca de modelo ou ajuste de `max_tokens`) ou exclusão de sessão foi declarado explicitamente com justificativa?
- *Falhas comuns:* alteração silenciosa de limiares, métricas ou regras de descarte pós-coleta (*HARKing* / racionalização pós-hoc).

**5.4 Procedimentos de coleta, validação e análise (0,375).** Critérios de equivalência funcional, controle de viés (ex.: revisão independente da versão D, ordem aleatorizada de pares), estratégia de amostragem/piloto e pacote estatístico (ou protocolo de campo, se aplicável) claramente descritos e coerentes com a Fundamentação.

---

## 6. Resultados e Discussão (2,50 — 4 × 0,625)

**6.1 Cobertura dos objetivos e clareza dos achados (0,625).** Apresenta resultados completos para cada benchmark/estudo prometido (ex.: B1 nos dois cenários + custo inicial; B2 nos dois níveis + cota de CPU; confronto pelo critério pré-registrado) de forma direta e rastreável.
- *Falhas comuns:* omitir cenário que deu resultado desfavorável; não aplicar explicitamente o critério de decisão definido na Metodologia.

**6.2 Rigor quantitativo e estatístico (0,625).** Relata integralmente os testes e medidas previstos: valores-$p$ ajustados (ex.: Holm-Bonferroni), intervalos de confiança (ex.: Hodges-Lehmann / *bootstrap*), tamanhos de efeito (ex.: delta de Cliff, deslocamento relativo mediano), variância intra vs. intersessão, decomposição potência vs. duração, taxas de equivalência e **taxas de descarte por versão** (ou rigor analítico equivalente em estudos qualitativos).
- *Falhas comuns:* reportar apenas médias sem dispersão/IC; confundir ausência de significância estatística com prova de equivalência; esconder taxa de descarte ou sessões excluídas; aritmética inconsistente entre tabelas e texto.

**6.3 Qualidade visual e integridade de figuras, tabelas e quadros (0,625).** Gráficos, tabelas e quadros legíveis, autoexplicativos, com unidades claras, legendas e fontes ABNT, citados no texto corrido e coerentes com os números narrados.
- *Falhas comuns:* figuras ilegíveis ou sem unidade no eixo; tabela não referenciada no texto; número no parágrafo divergente da tabela.

**6.4 Discussão crítica e ausência de extrapolação (0,625).** Interpreta os resultados à luz do problema e dos trabalhos relacionados, discute resultados nulos ou contrários à hipótese, amortização de custo inicial e limites práticos — **sem extrapolar** para domínios, modelos ou hardwares não testados.
- *Falhas comuns:* afirmar generalidade absoluta a partir de um único estudo de caso ou um único modelo; ignorar explicações alternativas para os achados.

---

## 7. Ameaças à Validade e Limitações (0,75 — 2 × 0,375)

**7.1 Cobertura sistemática pós-coleta (0,375).** Ameaças organizadas sistematicamente (ex.: taxonomia de Wohlin et al. — interna, externa, de construto e de conclusão) e **atualizadas com o que efetivamente ocorreu na execução** (não apenas hipóteses copiadas do pré-projeto).
- *Verificar:* no caso deste repositório, confirmar que o bloco comentado em `2-textuais/5-conclusao.tex` foi convertido em prosa atualizada e revisada após a coleta.

**7.2 Honestidade das limitações e fronteira de generalização (0,375).** Declara explicitamente limitações estruturais do recorte (ex.: atributos não medidos, assimetria provedor comercial × modelo auto-hospedado, estimativa conservadora de CPU, sensibilidade à margem escolhida) e como cada uma restringe as conclusões.

---

## 8. Conclusão e Trabalhos Futuros (0,75 — 2 × 0,375)

**8.1 Resposta à questão de pesquisa, síntese e verificação dos objetivos (0,375).** Responde objetivamente à pergunta de pesquisa com base exclusiva nas evidências do Cap. 5, retoma o atendimento de cada objetivo (geral e específicos) e resume as contribuições efetivas (arquitetural, experimental e prática).
- *Falhas comuns:* introduzir dados ou argumentos novos nunca apresentados antes; concluir de forma otimista além do que os dados suportam.

**8.2 Trabalhos futuros concretos (0,375).** Propostas específicas derivadas diretamente das limitações encontradas (ex.: outros modelos/GPUs, medição direta de CPU em Linux/RAPL, novos recursos proprietários, avaliação de resiliência/auditabilidade), evitando listas genéricas.

---

## 9. Formatação ABNT/`ufctex`, Texto e Referências (0,75 — 3 × 0,25)

**9.1 Linguagem acadêmica e correção gramatical (0,25).** Clareza, concisão, impessoalidade, ortografia, concordância e ausência de meta-comentários de planejamento ou jargão solto sem definição (citar exemplos reais com localização).

**9.2 Formatação ABNT/`ufctex` e limpeza documental (0,25).** Conformidade com o template da UFC (`documento.tex` com `\entregaparcialfalse`, ano atualizado, pré-textuais coerentes, listas de figuras/quadros/tabelas/siglas corretas, legendas e fontes nos elementos gráficos) e **zero** marcadores `\pendencia{...}`, `TODO` ou artefatos de exemplo do template no PDF final.

**9.3 Integridade bibliográfica (0,25).** 100% das citações resolvem em `referencias.bib`, zero entradas órfãs (salvo se justificadas), padrão ABNT uniforme (ex.: caixa de sobrenomes, partículas como `da`/`de`, datas de acesso, rótulos de preprint/documentação técnica) e zero erros de compilação BibTeX/LaTeX.

---

## 10. Prontidão para Defesa Final (0,50 — 1 × 0,50)

**10.1 Prontidão documental para submissão à banca (0,50).** Documento fechado para entrega (sem pendências abertas, compilação limpa, apêndices completos com ADRs e dados/protocolos relevantes) e argumentação sólida frente às perguntas mais prováveis de banca sobre o recorte, os resultados e as limitações.

---

## Critério Eliminatório — Coerência Interna

O trabalho só está **apto à defesa** quando existe alinhamento completo nos cinco elos:
1. **Problema ↔ Objetivo Geral:** os objetivos efetivamente respondem à pergunta de pesquisa.
2. **Objetivos Específicos ↔ Metodologia Executada:** cada objetivo tem procedimento real executado (sem etapas órfãs nem objetivos descobertos).
3. **Metodologia Executada ↔ Resultados:** todas as métricas, cenários, controles e testes declarados aparecem executados e reportados no Cap. 5 (ou desvios estão justificados).
4. **Resultados ↔ Conclusão e Resumo:** as conclusões e o resumo derivam estritamente dos dados relatados, sem contradições nem extrapolações.
5. **Monografia ↔ `context/` (quando disponível):** coerência com `context/research_spec.md`, `context/decisions.md` e `context/protocols/` pré-registrados.

- **Apto à defesa:** todos os elos fecham sem falhas críticas.
- **Apto com ressalvas:** elos fecham no essencial, mas há pendências pontuais corrigíveis antes do depósito final.
- **Não apto à defesa:** capítulo final ausente/incompleto, objetivo não respondido, falha estatística ou metodológica grave não mitigada, ou contradição direta entre dados e conclusão.
