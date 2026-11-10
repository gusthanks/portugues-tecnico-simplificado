# Changelog

Todas as mudanças relevantes deste projeto estão neste arquivo.
O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [1.1.0] - 2026-11-10

> **English summary:** support for agent teams (structured hand-off, anti-slop filter, `--formato agente` self-check loop), a pragmatic rigor level for software docs, Mermaid label checks, CI, a corrected MIT license that keeps 0xpili's copyright, and Hermes-specific wording generalized to any agent.

### Adicionado

- Protocolo de transferência entre agentes (handoff) com quatro campos: Objetivo, Status, Contexto e Ação Requerida (Seção 11).
- Filtro anti-slop (Regra 1.17): a ferramenta aponta saudações de cortesia, clichês de transição, conclusões genéricas e emojis.
- Nível de rigor `--rigor pragmatico` (padrão) para documentação de software e agentes. O nível `--rigor estrito` mantém o vocabulário fechado.
- Formato de saída `--formato agente` para o ciclo de auto-correção de agentes.
- Verificação dos textos de nós e arestas de diagramas Mermaid (Regra 10.2).
- Exemplos de comunicação entre agentes em `examples/comunicacao-agentes.md`.
- Suíte de testes unitários em `tests/test_pts_check.py`.
- Validação contínua com GitHub Actions: testes e verificação dos arquivos Markdown da skill.
- Bloco curto em inglês no topo do README.

### Alterado

- As menções ao Hermes agora são genéricas. A skill serve para qualquer agente, e o Hermes Agent é um exemplo.
- O arquivo `examples/comunicacao-agentes-hermes.md` agora tem o nome `examples/comunicacao-agentes.md`.
- A Regra 1.17 agora tem a marca **[Agentes]** no lugar de **[Hermes]**.
- `SKILL.md` executa a ferramenta com `python3` e com o caminho relativo à pasta da skill.
- O README usa `python3` em todos os comandos.

### Corrigido

- `LICENSE` agora tem o texto MIT padrão, com o copyright de 0xpili (autor da skill original) e de Gustavo Costa (gusthx).
- `NOTICE.md` explica a origem de `scripts/pts_check.py` e a relação com a skill original.
- Correções de voz passiva na documentação da própria skill.

## [1.0.0] - 2026-10-03

Primeira versão: `SKILL.md`, regras de escrita, vocabulário recomendado, substituições, exemplos antes e depois e a ferramenta `scripts/pts_check.py`.

[1.1.0]: https://github.com/gusthanks/portugues-tecnico-simplificado/compare/6954f6c...v1.1.0
[1.0.0]: https://github.com/gusthanks/portugues-tecnico-simplificado/commit/6954f6c
