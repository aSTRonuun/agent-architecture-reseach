# Projeto e avaliação experimental de uma camada arquitetural (*harness*) para integração de modelos de IA em aplicações *web*: custo de substituição do provedor e custo energético

Monografia e planejamento operacional do Trabalho de Conclusão de Curso (TCC) de **Vitor Manoel Alves da Silva**, no curso de Bacharelado em **Engenharia de Software** da **Universidade Federal do Ceará (UFC) — Campus de Quixadá**.

## Objetivo da pesquisa

Projetar e avaliar experimentalmente uma camada arquitetural intermediária (*harness*) entre aplicações *web* e provedores de modelos de IA, confrontando o **custo de substituição do provedor** (*Benchmark* 1) com o **custo energético** da interposição da camada (*Benchmark* 2), em comparação com a integração direta ao provedor.

## Separação de repositórios (TCC II)

- **Este repositório (`agent-architecture-reseach`):** monografia em LaTeX (`ufctex`/`abntex2`), pasta `context/` (especificação congelada, decisões, protocolos pré-registrados e acompanhamento) e figuras/tabelas finais de resultados. Mantém-se leve e compatível com compilação local e Overleaf.
- **Repositório experimental (separado):** biblioteca do *harness*, aplicação *web* nas versões H e D, suíte comum de equivalência funcional, coletores de métricas/telemetria (B1 e B2) e scripts de análise estatística.

> **Snapshot do TCC I:** a versão final entregue do projeto de TCC I (incluindo `entregas/`, PDF final, apresentação e histórico completo de revisões) está preservada na tag Git **`tcc1-final`** (commit `1198a18`).

## Estrutura do repositório

```text
agent-architecture-reseach/
├── documento.tex          # Arquivo raiz da monografia (template ufctex/abntex2)
├── Makefile               # Compilação via pdflatex (padrão) ou tectonic
├── context/               # Especificação congelada, decisões, protocolos pré-registrados e tracker do TCC II
│   ├── README.md          # Regra de fluxo e convenção de pré-registro
│   ├── research_spec.md   # Contrato metodológico fiel ao TCC I entregue
│   ├── decisions.md       # Decisões fechadas (base direta para os ADRs)
│   ├── tracker.md         # Ponto de entrada: cronograma das 13 atividades e pendências
│   ├── protocols/         # Protocolos pré-registráveis de B1 e B2
│   └── papers/            # Textos integrais de consulta direta
├── 1-pre-textuais/        # Resumo, abstract, lista de siglas e agradecimentos
├── 2-textuais/            # Capítulos (Introdução, Trabalhos Relacionados, Fundamentação, Metodologia, Resultados, Conclusão)
├── 3-pos-textuais/        # Referências BibTeX e apêndices (ADRs, busca bibliográfica, delimitação do harness)
├── figuras/               # Figuras e gráficos dos resultados (B1 e B2)
├── lib/                   # Preâmbulo, classe ufctex.sty e brasão da UFC
└── .claude/skills/        # Skills de escrita e revisão acadêmica (incl. revisor-tcc2)
```

## Como compilar a monografia

### Com `tectonic` (recomendado localmente)
```sh
make tectonic
# ou diretamente:
tectonic documento.tex
```

### Com `pdflatex` + `bibtex` (padrão do template)
```sh
make compile
# para limpar arquivos auxiliares e PDF gerado:
make clean
```

> Na fase atual, `documento.tex` mantém `\entregaparcialtrue` (entrega do TCC I). Para compilar a monografia completa do TCC II (incluindo Resultados, Conclusão e Apêndice de ADRs), alterne para `\entregaparcialfalse`.

## Créditos do template

A formatação LaTeX baseia-se no template **ufctex** (adaptado do **ueceTeX2** de Thiago Nascimento e do **abnTeX2**), desenvolvido por Ednardo Moreira Rodrigues, Alan Batista de Oliveira e equipe bibliotecária da Universidade Federal do Ceará (UFC).
