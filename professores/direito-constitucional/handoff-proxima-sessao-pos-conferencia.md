# Handoff — próxima sessão de Direito Constitucional (pós-conferência de 2026-12-04)

> **Origem:** conferência da tarefa 1 da Meta 3 no ateliê (`conferencia-de-sessao`, backlog **1.51**) · **Como usar:** anexar no chat da **primeira** sessão de Constitucional depois de 2026-12-04. **Não sobe para a base** do Project: handoff fica só no repositório (`professores/direito-constitucional/`).
>
> A parte 1 é para o professor; a parte 2 é para o aluno, depois do fechamento.

---

## Parte 1 — Para o professor

O protocolo de registro (snapshot de abertura, autorização, gravação na base, releitura, backups do fechamento) é o da `analise-desempenho`. Siga-o; este handoff não o repete (D16). Aqui está só o que a conferência do ateliê deixou para esta sessão.

### 1. Antes do snapshot: confira se a base é a versão conferida

A base deste Project tem de estar assim:

| Arquivo | Estado esperado |
|---|---|
| `caderno-direito-constitucional.md` | carimbo com **Última atualização: 2026-12-04** · T8 · E33 · Linhas no dossiê: 31 · F1 · Cartões: 53 · Sessões: 1 teoria / 2 bateria / 1 mista |
| `flashcards-direito-constitucional.csv` | 53 cartões; o da **Súmula 267/STF** com `origem::T6` |
| `notas-de-melhoria-direito-constitucional.md` | tabela só com o cabeçalho, sem N# |

Se algo divergir (por exemplo, o cartão ainda com `origem::T5`, ou N1–N3 ainda no arquivo de notas), **pare** e diga ao aluno: o upload do ateliê não foi feito ou foi feito pela metade. Nada se grava sobre a versão errada.

### 2. Tarefa única: corrigir o carimbo do dossiê

O carimbo conta só as linhas da 2.1 e omite as **6 regras consolidadas da 2.2**. Corrija para o formato que os outros cadernos já usam:

```
**Linhas no dossiê:** 31 (2.1) + 6 regras consolidadas (2.2)
```

- **Reconte na hora**, nos arquivos, e não copie os números deste handoff se a sessão tiver acrescentado ou consolidado linhas (fricção 57: carimbo recontado, nunca somado).
- A data do carimbo passa a ser a data da sessão.
- Faça a correção **na primeira gravação da sessão**, junto com as entradas novas. Se a sessão não gerar entrada nenhuma, faça uma gravação só com esse ajuste, depois do snapshot confirmado.
- Inclua a correção no pedido de autorização, como item próprio.

**Pedido de autorização:** lista numerada, um item por decisão, cada um com o que significa em uma linha e resposta sim/não. Diagnóstico e autorização em perguntas separadas. É a sugestão do aluno registrada como fricção 61.

### 3. O que NÃO mexer

| Ponto | Por quê | O que fazer |
|---|---|---|
| Veredito das entradas E1–E33 (*acerto qualificado*, *erro*, *marquei X, gabarito Y*) | Espera a decisão do arquiteto na **fricção 48**; reescrever seria escolher no lugar da regra | Não reescrever. Entradas **novas** usam o vocabulário do template |
| Cartões `origem::Q11-cebraspe` e `origem::Q4-fgv` (×2) e a lacuna de cláusulas pétreas (origem *Q4 FGV/2024/ALEP*) | Não há regra para origem sem E# (**fricção 64**); o aluno não lembra se houve dúvida | Não reescrever. Se aparecer caso novo de cartão ou lacuna nascendo de questão sem E#, pergunte ao aluno e registre como nota de melhoria; não invente formato de origem |
| `Frente` do cartão da Súmula 267 | Só a tag mudou (T5 → T6), no ateliê | Nada |
| Prompt de estado (ainda diz *caderno nasce vazio* e *tarefa 4 da Meta 2*) | Prompt é do ateliê, pela `entrega-de-artefato` | Ignore essas duas frases; o caderno real e a tarefa que o aluno anunciar valem mais |

### 4. Fechamento

Pelo fechamento da `analise-desempenho`: os três arquivos vivos saem como **backup** no fim da sessão, inclusive o CSV pela rota de `outputs` se a base não regravar (fricção 40). Fricção nova vai para o arquivo de notas, com N#. **Confira a entrega dos backups antes de declarar a sessão encerrada** (fricção 21).

---

## Parte 2 — Para o aluno, depois do fechamento

### 1. Salvar os arquivos do fechamento na pasta do repositório

Baixe os backups do fechamento e salve em:

```
~/Projetos/pessoal/sistema-professores/professores/direito-constitucional/
```

- Substitua os arquivos que já estão lá. O nome tem de ser **exatamente** `caderno-direito-constitucional.md`, `flashcards-direito-constitucional.csv` e `notas-de-melhoria-direito-constitucional.md`.
- Se o navegador salvar com sufixo (`caderno-direito-constitucional (1).md`), renomeie antes de commitar.
- Se o CSV saiu só por `outputs`, suba também na base do Project de Constitucional (fricção 40).

### 2. Commitar pelo Claude Code

No terminal do VS Code:

```bash
cd ~/Projetos/pessoal/sistema-professores
claude
```

Cole o texto abaixo, trocando `AAAA-MM-DD` pela data da sessão:

```text
Tarefa: commitar a sessão de Direito Constitucional de AAAA-MM-DD. Siga o CLAUDE.md deste repositório. Não edite o conteúdo de nenhum arquivo, não use "git add ." e não faça push.

1. Rode "git status" e me mostre os arquivos modificados e não rastreados. Se houver arquivo com sufixo de download, como "(1)", PARE e me avise.

2. Mostre o diff de cada arquivo abaixo e confira:
   a) professores/direito-constitucional/caderno-direito-constitucional.md: a linha do carimbo tem de trazer a data da sessão e "Linhas no dossiê: N (2.1) + M regras consolidadas (2.2)". As entradas antigas (T1-T8, E1-E33) não podem aparecer alteradas, salvo reincidência ou cruzamento anotado; se alguma aparecer reescrita, PARE e me mostre.
   b) professores/direito-constitucional/flashcards-direito-constitucional.csv: só linhas acrescentadas no fim. Nenhuma linha existente alterada; se alguma "Frente" mudou, PARE.
   c) professores/direito-constitucional/notas-de-melhoria-direito-constitucional.md: só linhas N# novas, se houver.
   Se algum diff mostrar o arquivo inteiro trocado (CRLF × LF), PARE.

3. Adicione pelo nome só os arquivos de professores/direito-constitucional/ que mudaram, mais professores/direito-constitucional/handoff-proxima-sessao-pos-conferencia.md se ele ainda não estiver commitado. Rode "git diff --cached --stat" e me mostre.

4. Commite com:
   título: direito-constitucional: sessão de AAAA-MM-DD (carimbo do dossiê corrigido)
   corpo: um resumo de uma linha do que a sessão registrou (T#, E#, cartões, notas).
   Se o Git reclamar de identidade, use só no comando:
   git -c user.name="Ricardo Lima Vieira" -c user.email="riclimavieira@gmail.com" commit ...

5. Qualquer outro arquivo modificado fica de fora: só liste no final.

6. Mostre "git log --oneline -3" e "git status". Não faça push.
```

Depois, rode `git push` você mesmo.

### 3. Fechar o laço no ateliê

Se a sessão registrou alguma coisa (T#, E#, cartão ou nota), rode `/conferencia-de-sessao` no Project-mãe com os arquivos do repositório. A conferência confirma o carimbo corrigido e tria as notas novas. Depois disso, este handoff está cumprido.
