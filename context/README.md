# Contexto Operacional — TCC II

Diretório de especificação, decisões, protocolos pré-registrados e acompanhamento vivo da execução do TCC II (Engenharia de Software — UFC Campus de Quixadá).

> **Histórico do TCC I:** a versão final entregue do projeto de TCC I (incluindo `entregas/`, planos anteriores `TCC_minimal_v5.md`/`Full-Research_v5.md` e o `action_log.md` completo) está preservada na tag Git **`tcc1-final`** (commit `1198a18`).

## Arquitetura de repositórios e regra de fluxo

O trabalho do TCC II divide-se em dois repositórios com papéis bem definidos:

1. **Este repositório (`agent-architecture-reseach`):** monografia em LaTeX (`documento.tex`, `1-pre-textuais/`, `2-textuais/`, `3-pos-textuais/`), pasta `context/` e figuras/tabelas finais de resultados. Mantém-se leve e compatível com compilação local (`tectonic`) e Overleaf.
2. **Repositório experimental (separado):** biblioteca do *harness*, aplicação *web* (versões H e D), suíte comum de equivalência funcional, coletores de métricas/telemetria (B1 e B2) e scripts de análise estatística.

**Regra de fluxo do TCC II:**
```text
context/ (especifica, decide e pré-registra)
   ↓
repositório experimental (implementa, executa B1/B2 e gera artefatos/dados)
   ↓
1-pre-textuais/ · 2-textuais/ · 3-pos-textuais/ (relata resultados e conclusões)
```

## Convenção de pré-registro científico

Para mitigar viés do experimentador e racionalização pós-hoc:

- Os protocolos em `context/protocols/b1_substitution.md` e `context/protocols/b2_energy.md` devem ser **congelados via commit Git na Atividade 4**, antes da implementação da versão D (Atividade 6) e de qualquer coleta (Atividades 7, 9 e 11).
- Ao congelar um protocolo, preencher seu bloco de metadados no topo com a **data**, o **hash do commit de congelamento** (neste repositório e no repositório experimental) e o estado `CONGELADO`.
- Qualquer desvio necessário durante a execução (ex.: ativação da contingência energética na Atividade 10) deve ser registrado em `context/decisions.md` com justificativa objetiva e impacto declarado nas limitações (`2-textuais/5-conclusao.tex`).

## Índice de arquivos

| Caminho | Papel | Atualização |
| :--- | :--- | :--- |
| `context/README.md` | Regras de fluxo, separação de repositórios e convenção de pré-registro | Apenas se o fluxo mudar |
| `context/research_spec.md` | Contrato metodológico fiel ao TCC I entregue (`1198a18`): problema, 5 OEs, modelos, critério 50%/5%, contingência e 13 atividades | Congelado (muda apenas via decisão formal registrada em `decisions.md`) |
| `context/decisions.md` | Registro enxuto de decisões fechadas (herdadas do TCC I + novas decisões do TCC II); fonte direta para os ADRs (`apendice-a.tex`) | Append-only a cada decisão fechada |
| `context/protocols/b1_substitution.md` | Protocolo executável e pré-registrável do *Benchmark* 1 (substituibilidade) | Congelar na Atividade 4 antes das trocas |
| `context/protocols/b2_energy.md` | Protocolo executável e pré-registrável do *Benchmark* 2 (piloto e coleta energética na H100) | Congelar na Atividade 4; atualizar parâmetros calibrados no piloto (Atividade 9) |
| `context/tracker.md` | **Ponto de entrada de cada sessão.** Checklist vivo das 13 atividades, pendências herdadas do TCC I e pendências LaTeX | Atualizar ao fim de cada sessão |
| `context/papers/` | Artigos completos de consulta literal (`1-s2.0-S0164121224003224-main.txt` — Liu et al., 2025; `3843778.3844518.pdf` — Morais et al., 2026; futuro `matinpour2026`) | Adicionar apenas textos integrais essenciais |

## Fluxo de trabalho por sessão

1. Abrir `context/tracker.md` e identificar a atividade ou pendência prioritária.
2. Consultar `context/research_spec.md` e o protocolo correspondente (`protocols/b1_substitution.md` ou `protocols/b2_energy.md`) antes de implementar ou redigir.
3. Registrar novas decisões arquiteturais ou metodológicas em `context/decisions.md` (e nos ADRs do repositório experimental quando aplicável).
4. Atualizar o status em `context/tracker.md` e fazer commits pequenos e descritivos.
