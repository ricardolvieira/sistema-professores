# Mapa do Sistema — Professores de Concurso

> **Versão 1.0** · 2026-08-11 · artefato **estável** (D18) · primeira versão — nasce dos D14, D17, D18, D21 e D22.

Retrato de uma página do conjunto. Para o *porquê* de cada peça, ver o documento de decisões; para o *estado* (versões, fila, fricções), ver o `backlog-atelie.md`. Este arquivo só descreve o **como** do todo — não repete o conteúdo de nenhum dos dois.

---

## 1. Camadas

| Camada | Papel | Muda com que frequência |
|---|---|---|
| **Pasta local sincronizada** (`06-sistema-professores/`) | fonte da verdade fria — onde todo artefato é editado e existe entre sessões (D22) | quando o arquiteto edita |
| **Conta Claude.ai** (skills) | cérebro compartilhado — inteligência reutilizável, dispara por relevância em qualquer Project (D3/D10) | raramente, em lote (D14) |
| **Project-mãe** (ateliê) | onde o sistema é projetado — decisões, backlog, este mapa | a cada sessão de ateliê |
| **Projects-filhos** (professores) | onde se estuda — prompt de estado + caderno vivo + apostila | caderno a cada sessão de estudo; prompt raramente |

`/mnt/user-data/outputs/` não é camada — é correia de transmissão entre a pasta local e as cópias em execução (D22), nunca fonte de nada.

---

## 2. Ciclo de vida de um registro (D14)

questão errada ou acerto com dúvida → **input do aluno** (motivo da escolha, `resolucao-questoes`) → comentário do professor → **diagnóstico confirmado** (dedução vira veredito só depois do aluno validar — nunca antes, D14/D19) → `analise-desempenho` propõe a entrada → **autorização explícita** → grava no caderno do Project-filho → **3 ocorrências do mesmo mecanismo** consolidam em regra → **passe de promoção** (periódico, no ateliê) sobe a regra à skill de disciplina → poda do caderno.

---

## 3. Quem escreve o quê / onde mora

| Artefato | Quem escreve | Execução (cópia quente) | Fonte fria (pasta local) |
|---|---|---|---|
| Skills (universais, disciplina, visual) | arquiteto, no ateliê | conta Claude.ai | `skills/` |
| Prompt de estado | arquiteto, no ateliê | Project-filho | `professores/<disc>/prompt-estado.md` |
| Caderno da disciplina | `analise-desempenho`, com autorização do aluno, na sessão de estudo | base do Project-filho | `professores/<disc>/caderno-<disc>.md` |
| Apostila (`.md`) | skill de ingestão (**B5** — ainda não operacional) | base do Project-filho | `professores/<disc>/apostila/` |
| Decisões de design | arquiteto, no ateliê | base do Project-mãe | `atelie/` |
| Backlog | arquiteto, no ateliê | base do Project-mãe | `atelie/` |
| Mapa do sistema (este arquivo) | arquiteto, no ateliê | base do Project-mãe | `atelie/` |

---

## 4. Rotinas

- **Sessão de estudo** (Project-filho): aluno traz a questão + o motivo da escolha → professor comenta (dial de suporte, visual por gatilho — D13) → diagnóstico confirmado → proposta de registro → autorização → caderno atualizado → aluno baixa e **re-sobe**.
- **Sessão de ateliê** (Project-mãe): consulta decisões/backlog → patch de skill/prompt/documento → versão embutida (D15) → empacotamento se for skill → backlog atualizado → handoff se a sessão esticar (fricção 8).
- **Passe de promoção** (periódico, no ateliê): revisão do dossiê de banca de cada disciplina → regras com 3+ ocorrências sobem à skill → poda do caderno.

---

## Diagrama

Ver `mapa-do-sistema-diagrama-v1_0.svg` — três camadas, dois tipos de project, setas de quem alimenta quem (Design System da `recursos-visuais`).

---

## Nota de escopo (v1.0)

Este mapa já reflete o layout ratificado da pasta local (D22) e a regra de fonte da apostila (D21) — ambos **decididos**, mas **ainda não operacionais**: a skill de ingestão (B5) não existe e a pasta local ainda não está em uso real. A camada "Pasta local" e a linha "Apostila" descrevem portanto o **alvo**, não o estado corrente — revisar quando o B5 rodar pela primeira vez.

---

## Histórico de versões

| Versão | Data | Mudança |
|---|---|---|
| 1.0 | 2026-08-11 | Criação (D18): camadas, ciclo de vida do registro, tabela de propriedade, rotinas, diagrama acompanhante. |
