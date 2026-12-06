# Sistema de Professores — repositório de histórico

Histórico e backup dos artefatos do sistema de estudos. **Não é fonte da verdade**
(D27): o artefato vive na cópia em execução — skill na conta, arquivo na base do
Project. Aqui fica o registro do que já foi entregue.

## Layout

| Pasta | O que guarda | Cópia em execução |
|---|---|---|
| `atelie/` | decisões, backlog, mapa (com o diagrama em PDF), template do caderno, notas de melhoria originais (histórico fechado), instruções | pasta do projeto "Mãe dos professores", em `atelie/` |
| `skills/<nome>/` | `SKILL.md` e `scripts/` de cada skill, mais o pacote `<nome>.skill` da versão entregue | skill instalada na conta |
| `professores/<disciplina>/` | prompt de estado, caderno, flashcards, notas de melhoria; handoffs de sessão (`handoff-<assunto>.md`), que não sobem para a base | base do Project-filho (exceto handoffs, colados no chat) |
| `professores/<disciplina>/material-revisao/` | material de revisão curado do fechamento de sessão (HTML único autocontido), um arquivo por conteúdo: `revisao-<disciplina>-meta-NN-tarefa-NN.html` | nenhuma: não sobe para a base (exceção ao espelhamento, como os handoffs) |

O caminho aqui espelha o caminho na base, para o diff ser comparável. As exceções são os handoffs e o `material-revisao/`, que não têm cópia na base.

## Convenções

- Nome de arquivo: minúsculas, hífen entre palavras, sem acento, **sem versão**.
- A versão fica na linha de versão do documento, na mensagem do commit e na tag,
  sempre com ponto (`8.9`).
- Um `commit` e um `push` por entrega. Sem CI, sem hooks, sem branches de feature.
- `git diff` antes de todo commit é verificação obrigatória, não opcional.
- Fim de linha: **LF** em todo arquivo de texto, imposto pelo `.gitattributes`
  (`* text=auto eol=lf`). Arquivo que chegar em CRLF é convertido no `git add`,
  para o diff mostrar só mudança de conteúdo.

## Apostilas

`professores/*/apostila/` é ignorada pelo Git: material de terceiro, grande e
regenerável a partir do PDF pela skill `conversao-apostila`.

O porquê de tudo está em `atelie/decisoes-de-design.md`.
