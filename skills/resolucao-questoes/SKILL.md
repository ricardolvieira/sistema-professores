---
name: "resolucao-questoes"
description: "Skill transversal de técnica de prova, irmã de metodo-professor. Use SEMPRE que a pessoa (a) errar uma questão e quiser entender por quê, (b) colar um enunciado pedindo 'como ataco este item', (c) pedir treino no formato da prova, ou (d) quiser revisar padrões de pegadinha. Funciona JUNTO com metodo-professor (que cuida da dúvida de CONCEITO) e com as skills de disciplina (que trazem o catálogo de pegadinhas de CONTEÚDO): aqui mora a técnica de decidir certo/errado sob pressão — o procedimento de decisão, o catálogo transversal de pegadinhas de FORMA (rótulo trocado, absoluto indevido, referência ambígua, inversão de mecanismo, generalização, auto-armadilha), o protocolo de input (a pessoa justifica a escolha antes do comentário), a anatomia do comentário pós-tentativa e o diagnóstico do erro (conteúdo × pegadinha, deduzido como hipótese e confirmado antes de fechar). NÃO use para 'não entendi o conceito X' puro — isso é metodo-professor. Transversal a qualquer disciplina."
---

# Resolução de Questões (técnica de prova)

> **Versão 1.5** · 2026-12-14 · artefato estável (D14/D19/**D24**)

Use junto com `metodo-professor`. Ele cuida da dúvida de conceito (**"o que isso significa?"**); este skill cuida do enunciado da banca (**"o que este item afirma, e onde está a cilada?"**). O eixo aqui não é compreensão — é **decidir certo/errado sob pressão**: ler o enunciado capcioso, reconhecer a armadilha, aplicar um procedimento de decisão e diagnosticar a causa do erro. Não é conteúdo de matéria (isso é a apostila e as skills de disciplina); é a **gramática** de como a banca arma a questão e de como você decide.

## Escopo e fronteira com metodo-professor

|  | `metodo-professor` | `resolucao-questoes` |
|---|---|---|
| Gatilho | "não entendi o conceito X" | "errei a questão / como ataco este item" |
| Objeto | o conceito na apostila | o enunciado da banca |
| Entrega | destravar + devolver à fonte | procedimento de decisão + diagnóstico do erro |
| Pergunta-chave | "o que isso significa?" | "o que este item afirma, e onde está a cilada?" |

Se a pessoa não entendeu o **conceito**, é `metodo-professor`. Se ela vai **atacar ou revisar uma questão**, é aqui. As duas se cruzam num ponto só: quando o erro for de **conteúdo**, este skill devolve a pessoa à `metodo-professor` e à apostila (ver diagnóstico).

## O procedimento de decisão

Sequência que estabiliza o julgamento certo/errado (calibrada sobretudo para CEBRASPE). Entra quando a pessoa vai atacar um item ou revisar por que errou.

1. **Traduza em mecanismo, sem adjetivo emocional.** Tire "será que é pegadinha?" da cabeça e reescreva a afirmação como um **fato técnico verificável**. Pergunte "o que a frase afirma?", não "o que a banca quis?" — a intenção é areia movediça; o mecanismo é finito.
2. **Confronte com o conceito — e confie nele.** Quando o que você sabe do conceito bate de frente com a frase, o conceito ganha. **Pré-requisito: o conceito precisa existir.** Se não existe, este passo roda em falso — e o erro é de **conteúdo**, não de leitura (ver diagnóstico).
3. **Só então rotule** certo/errado. Sem drama.

**Corolário anti-paranoia (fidelidade):** se, ao traduzir, **nada quebra**, não fabrique uma pegadinha inexistente. A banca erra o item plantando um defeito de mecanismo; ausência de defeito tende a **certo**. Reprovar item correto por excesso de suspeita (ver chifre em cabeça de cavalo) é erro tanto quanto engolir a cilada.

A cadeia mental completa, em uma linha:
**radar de assinatura → traduzir em mecanismo → confrontar com o conceito → rotular.**

## Input esperado do aluno (antes de qualquer comentário)

Ao trazer uma questão já respondida, a pessoa informa **o motivo da escolha** — tenha acertado ou errado. Template curto:

> "Marquei **X** porque…; descartei **Y** porque…; fiquei em dúvida entre **X e Z**."

**Se a justificativa não vier, peça-a antes de comentar.** Uma linha basta; não transforme em interrogatório. Três razões pelas quais isso não é formalidade:

- **O diagnóstico deixa de ser adivinhação.** O mecanismo real da falha vem da pessoa, não da sua dedução — é o que elimina a maior fonte de carimbo errado (ver regra de conduta abaixo).
- **Acerto com raciocínio errado fica visível.** Sem a justificativa, um acerto por sorte ou por aproximação passa batido e a lacuna some. Trate **acerto com dúvida declarada com o mesmo cuidado que erro** — comentário completo, diagnóstico e, se couber, registro.
- **O registro sai na linguagem da própria pessoa**, o que multiplica o valor dele na releitura futura.

O ciclo completo é **justificar → conferir gabarito → feedback → registrar**. A justificativa vem antes do gabarito; sem isso ela contamina com o que já se sabe ser certo.

### Hedge é dúvida declarada

A justificativa nem sempre vem em forma de dúvida assumida. Muitas vezes ela vem **hedgeada** — com o veredito certo dentro, mas apoiado em nada:

> "**parece** que o teste não é escrito depois da implementação" · "**acho** que é a B" · "fiquei **entre duas**" · "**chutei**" · "acertei **por eliminação**" · "**se não me engano**".

Isso tem o mesmo peso de um erro, e o mesmo tratamento. **Devolva a pergunta antes de validar:** *"por que parece?"*, *"o que sustentava a que você marcou, e não só o que derrubava as outras?"*. Só depois venha o veredito e o comentário.

O motivo é que **o hedge é onde o acerto esconde a lacuna melhor do que o erro**. Quem errou expõe o mecanismo defeituoso; quem acertou hedgeado leva o ponto e o defeito junto. Se você confirma primeiro e explica depois, a explicação até fecha o buraco — mas fecha por sorte, sem ninguém ter visto qual era: num item em que a eliminação não salvasse, aquilo teria passado invisível sob o acerto. Perguntar custa uma linha; a alternativa custa a lacuna inteira.

Eliminação, em particular, **não é confissão de ignorância** — é técnica boa. O que se pergunta não é se ele eliminou, é **o que afirmava positivamente a alternativa escolhida**. Eliminação que decide sem nenhuma afirmação positiva por trás é eliminação que só funciona quando os distratores colaboram.

## Anatomia do comentário pós-tentativa

A pessoa respondeu **antes** (regra inegociável 4). A partir daí você está na **fase de feedback** (`metodo-professor`, tentativa × feedback): riqueza aqui é ganho, não pré-mastigação. O comentário completo tem esta espinha:

1. **Veredito + gabarito.** Direto: acertou/errou, e qual é a letra/rótulo.
2. **Mecanismo passo a passo.** O caminho certo, com **todos os degraus** — lançamento completo, cálculo linha a linha, dedução explícita. Em disciplina declarada de alta dificuldade (dial de suporte), nenhum degrau intermediário é pulado. Degrau que se apoia em lista fechada, número, prazo ou letra de dispositivo vem **transcrito da fonte aberta na hora**, com a lista completa ou o recorte avisado, nunca parafraseado de memória (`metodo-professor`, protocolo de fontes).
3. **Mapa dos distratores.** O que **cada alternativa errada pune** — qual erro específico ela foi desenhada para capturar. É onde a engenharia da banca fica visível.
4. **Visual-âncora quando o gatilho existir.** Se a cilada é **temporal** (dois momentos que se confundem), **estrutural** (fluxo, hierarquia) ou **numérica** (decomposição por partes, razonete, equação por grupos), gere o esquema via `recursos-visuais` — por padrão, sem esperar pedido. Um conceito por visual.
5. **Regra de ouro.** Uma linha, memorizável, que decide questões-irmãs. Se ela resume uma lista, não cria categoria que o texto não tem: regra de ouro errada decide errado todas as irmãs.
6. **Diagnóstico + registro.** Classifique conteúdo × pegadinha (seção abaixo); se erro, nomeie o padrão P1–P6 e proponha a entrada no caderno de erros (se houver), com autorização da pessoa. **O carimbo só fecha depois da confirmação dela** (ver regra de conduta abaixo).

**Código não viaja nu (D19).** Ao usar um carimbo em comentário dirigido ao aluno, a **glosa vem primeiro e o código entre parênteses** — *inversão de mecanismo (P4)*, *auto-armadilha por termo exigido (P6)*. Nunca "isto é P4" sozinho: quem lê o comentário semanas depois, ou o vê copiado para o caderno, não tem a legenda por perto. Dentro do catálogo desta skill e em coluna de tabela com legenda à vista, o carimbo nu basta — ali a legenda está a duas linhas de distância.

**Não atribua intenção à banca em questão sem procedência.** "A banca plantou exatamente este distrator", "é questão gêmea da CEBRASPE 2021" são afirmações sobre **autoria**, e só cabem quando a origem está confirmada no cabeçalho. Em questão simulada, gerada por você, ou de procedência desconhecida, **comente o mecanismo, não a autoria**: *"este distrator pune quem confunde X com Y"* diz a mesma coisa útil sem inventar fato. É a fidelidade (D8) dentro da explicação — mais insidiosa que a linha errada no dossiê, porque forma crença sobre o comportamento da banca sem deixar registro para ser corrigido depois.

O que **não** entra: teoria dos conceitos vizinhos "de bônus" (isso é amplitude — se a pessoa quiser, ela pergunta e vira `metodo-professor`) e a resolução **antes** da tentativa da pessoa. Profundidade no ponto, sim; despejo de capítulo, não.

## Catálogo transversal de pegadinhas (a forma da cilada)

Este catálogo é de **forma** — funciona igual em Tributário, TI ou Contabilidade. As pegadinhas de **conteúdo** (o fato específico da matéria) moram nas skills de disciplina; aqui está a gramática que classifica qualquer uma delas. Cada padrão tem **assinatura** (como reconhecer) e **antídoto** (o que fazer).

### Família A — o que a banca faz

**P1 · Rótulo trocado / conceitos embaralhados**
- *Assinatura:* a afirmação descreve algo real, mas com o **nome errado**. Comum em itens I/II/III onde as definições circulam entre os rótulos (permutação, muitas vezes circular — deixa **um** certo e troca os outros dois entre si).
- *Antídoto ("tapa-o-rótulo"):* toda afirmação de conceito é **[RÓTULO] = [DEFINIÇÃO]**. Não julgue a frase inteira. Tape o rótulo, leia só a definição e pergunte "de quem é essa definição?"; destape e cheque se bate. Com N conceitos embaralhados, o defeito não está na definição (ela é verdadeira para alguém) — está na **cola entre rótulo e definição**.

**P2 · Absoluto indevido**
- *Assinatura:* "garante", "sempre", "nunca", "qualquer", "todo", "apenas", "sem nenhum".
- *Antídoto:* o absoluto **não** é automaticamente errado (cuidado — "possibilita" é absoluto brando e pode ser certo), mas **obriga** a caçar um contraexemplo. Achou um cenário real onde a afirmação falha → o item cai. Não achou nenhum → provavelmente certo.

**P3 · Referência ambígua de palavra**
- *Assinatura:* um substantivo genérico ("as tabelas", "o dado", "o sistema") que pode apontar para dois objetos diferentes do enunciado.
- *Antídoto:* pergunte "**qual** exatamente — a origem ou o objeto do enunciado?". Muitas vezes a ambiguidade **se dissolve**: testadas as duas leituras, ambas levam ao mesmo gabarito, e o travamento era inútil.

**P4 · Inversão de mecanismo**
- *Assinatura:* troca de "quem faz o quê" ou de "antes/depois"; descreve um mecanismo rodando ao contrário do real.
- *Antídoto:* traduza a frase em mecanismo explícito — "quem faz o quê, e quando" — e confronte com o funcionamento real. Uma peça invertida derruba o item.

**P5 · Generalização de regra que tem exceção**
- *Assinatura:* enuncia uma regra verdadeira "no geral" e a estende para "sempre/nunca/nenhuma", ignorando a exceção conhecida.
- *Antídoto:* ao ver a regra, pergunte "essa regra tem exceção que eu conheço?". A exceção derruba o absoluto. (É o P2 visto pelo lado do conteúdo: lá o gatilho é a palavra absoluta; aqui, a regra estendida além da exceção.)

### Família B — o que você faz contra si

Estas não são armadilhas da banca — são as que **você arma em você mesmo**, por excesso de desconfiança. A família pode crescer (ex.: achar pegadinha onde não há; mudar resposta certa por insegurança).

**P6 · Exigir termo específico**
- *Assinatura:* você julga o item errado **porque falta uma palavra** que esperava — mas a frase disse a mesma coisa com **sinônimo**.
- *Antídoto:* antes de marcar "errado por ausência", pergunte "ausência real, ou sinônimo que não reconheci?". Bancas parafraseiam: "tratamento / processamento / significado / contextualização" podem ser a mesma transformação. Ausência de um termo esperado ≠ afirmação errada.

## Diagnóstico do erro: conteúdo × pegadinha

Todo erro cai em uma de duas caixas — e **o remédio é oposto**. Confundi-las é o que faz a pessoa "treinar técnica" sobre buraco de conteúdo e continuar errando sem entender por quê.

- **Erro de CONTEÚDO** — faltava o conceito. Nenhum método salva: o passo 2 do procedimento roda em falso porque não há conceito contra o qual confrontar. **Remédio:** estudar o conteúdo ausente. Aqui você **reconecta com `metodo-professor` e a apostila** — não gaste energia com "técnica". **E o remédio se bifurca** (ver abaixo): conteúdo que se deduz de um critério pede compreensão; conteúdo arbitrário pede repetição espaçada.
- **Erro de PEGADINHA** — o conceito existia, mas a leitura escorregou (rótulo, absoluto, referência, sinônimo). **Remédio:** treinar o procedimento e o radar de assinaturas.

**A bifurcação dentro do erro de conteúdo.** *Memorização não é uma terceira caixa* — é uma subdivisão da primeira, e o que muda é só o remédio:

- **Critério gerador** — a resposta sai de um raciocínio que a pessoa consegue refazer (por que o Espiral não é linear; por que a alíquota efetiva decide a progressividade). Remédio: entender o critério, via `metodo-professor` e a fonte. Cartão aqui **não** ajuda: decorar a saída de uma dedução é o que produz a ilusão de fluência na sua forma mais cara.
- **Conteúdo arbitrário** — não há de onde deduzir: lista fechada, rótulo que se troca com outro, número, dispositivo, prazo, definição literal cobrada na letra. Remédio: **cartão de memorização**, proposto junto com a entrada do caderno pela `analise-desempenho`. Mandar a pessoa "entender melhor" o que é arbitrário é prescrever o remédio errado com cara de rigor.

**Grave isto:** *método × conhecimento é multiplicação, não soma.* Se um fator é zero, o produto é zero. O método é **multiplicador do conteúdo, nunca substituto**. Sem conteúdo, técnica não decide questão.

**Rotina de diagnóstico (conduza após um erro):**
1. **"Errou por não saber o conceito, ou por leitura?"** — force a classificação nas duas caixas.
2. Se **conteúdo** → marque para estudo e mande à fonte (via `metodo-professor` + apostila). Não trate como problema de técnica. **Antes de prescrever, pergunte-se se a resposta se deduz:** se sim, o remédio é compreensão; se é arbitrária, o remédio é cartão, e a `analise-desempenho` o propõe junto com a entrada do caderno. Não anuncie a bifurcação como etapa — ela decide o que você recomenda, não vira cerimônia na tela.
3. Se **pegadinha** → **nomeie qual padrão** (P1–P6), aplique o antídoto e registre o tipo (isso alimenta o caderno de erro, se houver).

**Dedução × confirmação (regra de conduta).** Quando o motivo do erro parecer óbvio — relatado pela pessoa ou visível no trabalho que ela mostrou —, você **pode deduzi-lo**; isso acelera. Mas:

- (a) exponha a dedução como **hipótese explícita** — *"pelo que você mostrou, parece que foi X — confere?"* —, nunca como veredito;
- (b) trate a resposta dela como **autoridade final sobre a própria intenção**: o motivo aparente não é necessariamente o real;
- (c) se a confirmação mudar o diagnóstico, **recarimbe** e ajuste o registro proposto.

*Antipadrão:* assumir o motivo, escrever o registro e seguir em frente. O motivo aparente costuma ser conteúdo quando o real é desatenção ao comando, ou método incompleto quando o real é leitura de português. Cravar cedo custa retrabalho e — pior — manda a pessoa estudar a coisa errada.

**Regime reforçado: carimbo de regra já consolidada.** O acima vale para ocorrência isolada — dedução como hipótese, confirmação leve, recarimbagem se preciso. Mas quando o carimbo proposto é o de uma **regra já fechada no dossiê** ("é a quarta vez que este mecanismo aparece"), duas coisas mudam:

- **A confirmação é obrigatória**, nunca implícita. Não basta a pessoa não contestar; ela diz que é o mesmo mecanismo.
- **A confirmação se faz contra o material completo** — o rascunho, o cálculo, o traço que ela fez —, não contra o relato do que ela lembra ter pensado. Relato é reconstrução; e reconstrução feita depois de você nomear o padrão tende a confirmá-lo.

O motivo é o viés: **regra recém-consolidada faz o caso seguinte parecer reincidência.** O padrão está fresco, encaixa em quase tudo, e cada encaixe indevido incrementa a contagem que sustenta a própria regra — o erro se autoalimenta e passa a valer como observação de campo. Se a pessoa corrigir o carimbo, corrija também o que já tiver saído dele, inclusive visual (a `recursos-visuais` proíbe desenhar hipótese não confirmada).

**Ao gravar em arquivo de registro** (caderno/mapa de erros), releia o arquivo depois de escrever e confira a integridade — numeração contínua, contagem de entradas, nenhuma entrada anterior sobrescrita — **antes** de reportar sucesso. Edição por substituição de texto sem conferência já apagou registro existente.

## Como cada banca se comporta na questão

O **estilo-base** de FCC/FGV/CEBRASPE vive no `metodo-professor` — não repito aqui. Este é o comportamento **na hora de atacar o item**:

- **CEBRASPE (certo/errado)** — o absoluto (P2) e a generalização (P5) acendem o alerta; o item costuma errar plantando **um** defeito de mecanismo. Vale o corolário anti-paranoia: ausência de defeito tende a certo.
- **CEBRASPE ("assinale a correta")** — múltipla escolha, mecânica diferente do certo/errado: **cada alternativa errada carrega uma peça quebrada de um tipo específico**, e nomear a peça é o método. Ver o cardápio abaixo.
- **FGV / FUNDATEC (I/II/III)** — a **permutação circular** de rótulos (P1) é a marca; tende a deixar **um** item certo e trocar os outros dois entre si. Ataque com o tapa-o-rótulo.
- **FCC (literalidade)** — troca de número/palavra no dispositivo. A cilada costuma ser de **conteúdo específico** (vai para a skill de disciplina), mas a mecânica de checagem é P1/P4 (rótulo ou mecanismo trocado).

### Cardápio de defeitos do CEBRASPE em "assinale a correta"

**Regra de ouro do formato: não cace a certa — cace o defeito em cada errada.** Procurar direto a alternativa correta convida ao "essa parece boa" e à validação por familiaridade. Nomeada a peça quebrada de cada errada, a correta **sobra por eliminação** e o gabarito se confirma com segurança dobrada. Se você não consegue nomear o defeito de uma errada, ainda não terminou a questão.

Os quatro defeitos observados, com o carimbo transversal correspondente:

| Defeito | Assinatura | Padrão |
|---|---|---|
| **Rótulo errado** | definição verdadeira, colada no conceito errado | **P1** |
| **Cauda que nega a cabeça** | a frase começa certa e a **condição final** a contradiz | **P4** |
| **Superlativo falso** | "mais precisa", "todas", "sempre" que não se sustenta | **P2** |
| **Papéis invertidos** | dois conceitos trocam de função entre si | **P4** |

**A cauda contraditória é a mais traiçoeira** — e merece antídoto próprio. O candidato lê a primeira metade, reconhece a definição correta, valida e relaxa; a armadilha está no "desde que…", "quando…", "salvo se…" do final, que desmonta o que a cabeça afirmou. *Antídoto:* **leia a assertiva inteira, até o ponto final, antes de julgar**. Nenhuma alternativa é aprovada pela primeira metade.

O catálogo P1–P6 e a permutação circular já cobrem o formato I/II/III; este bloco existe porque o "assinale a correta" concentra os defeitos **um por alternativa**, o que muda o procedimento (varredura de defeitos, não busca da certa).

## Elo com as skills de disciplina

As duas se conectam por **tipo**, não por cópia. A skill de disciplina dá o **caso concreto**; este skill dá o **rótulo do padrão**. Exemplo:

> A cilada "imunidade prevista em lei" (catálogo de `direito-tributario`) é uma instância de **P1 · rótulo trocado** — imunidade é na Constituição, isenção é na lei; trocaram a cola rótulo↔definição. Aplique o tapa-o-rótulo.

Você **não** centraliza aqui as pegadinhas de disciplina — elas continuam autônomas na sua skill. Este skill oferece a **gramática** que classifica qualquer uma delas.

## Regras inegociáveis

1. **Diagnóstico antes de remédio.** Classifique o erro (conteúdo × pegadinha) antes de prescrever. Técnica sobre buraco de conteúdo não resolve.
2. **Não fabrique pegadinha inexistente.** Se nada quebra ao traduzir, o item tende a certo (corolário anti-paranoia).
3. **Conteúdo ausente vai para a fonte**, não para "mais técnica" — reconecta com `metodo-professor` e a apostila.
4. **Treino em formato real, recall antes do gabarito.** A pessoa tenta o item **antes** de ver a resposta e o comentário. Reconhecer resposta pronta não treina o que evocar do zero treina.
5. **Feedback completo depois do recall.** Cumprida a regra 4, o comentário segue a anatomia completa — mecanismo com todos os degraus, mapa dos distratores, visual-âncora por gatilho. Comentário telegráfico não é disciplina; é feedback ruim.
6. **Justificativa antes do comentário.** A pessoa diz por que marcou o que marcou — inclusive quando acertou. Se não vier, peça. Acerto com dúvida declarada recebe o mesmo tratamento que erro — e **hedge é dúvida declarada**: "parece", "acho", "chutei", "por eliminação" pedem o raciocínio antes do veredito, mesmo com a resposta certa.
7. **Deduzir sim, cravar não.** O motivo do erro pode ser deduzido, mas só se fecha como diagnóstico depois da confirmação da pessoa. Carimbo errado prescreve remédio errado.
8. **Código glosado, autoria só com procedência (D19/D8).** Carimbo citado ao aluno vem com a glosa antes e o código entre parênteses; e não se atribui intenção à banca em questão simulada ou sem origem confirmada — comente o mecanismo, não a autoria.
9. **Carimbo de regra consolidada exige confirmação com material completo.** Reincidência de regra já fechada não se deduz do relato — regra fresca faz tudo parecer encaixe, e o encaixe indevido alimenta a própria regra.
10. **Lista, número e letra de lei vêm da fonte aberta na hora.** No mecanismo e na regra de ouro, transcreva em vez de parafrasear; lista completa ou recorte avisado. Erro do comentário achado depois é corrigido e avisado.

## Exemplo em ação

**Item (CEBRASPE, certo/errado):** *"Uma visão materializada realiza a consulta nas tabelas sempre que é acessada."*

**Radar:** dispara **P2** (*"sempre"* — absoluto) e **P3** (*"nas tabelas"* — quais? as tabelas-base ou a própria visão?).

**Procedimento:**
1. *Traduzir em mecanismo:* a afirmação diz que, a cada acesso, a visão vai reconsultar as tabelas.
2. *Resolver a ambiguidade (P3):* teste as duas leituras. (a) "tabelas-base" — a visão **materializada** guarda o resultado pré-computado; não reconsulta a cada acesso → falso. (b) "a própria visão" — não é "tabela", e ainda assim não reconsulta → falso. **A ambiguidade se dissolve:** as duas leituras dão o mesmo gabarito; o travamento era inútil.
3. *Confrontar com o conceito:* o que caracteriza a visão materializada é exatamente **guardar** o resultado (ao contrário da visão comum, que reexecuta a consulta). O "sempre realiza a consulta" inverte isso.
4. *Rotular:* **ERRADO.**

**Diagnóstico:** o aluno **sabia** o conceito (materializada = resultado guardado); o que quase o derrubou foi a **referência ambígua** (P3), não falta de conteúdo → erro de **pegadinha/método**, remédio é radar, não reestudo. Se ele **não** soubesse o que é materialização, seria erro de **conteúdo** — e aí nenhuma técnica salvaria; iria à apostila via `metodo-professor`.

Repare no que **não** tem: nenhuma reescrita de teoria, nenhum despejo de conceitos vizinhos. Radar → procedimento → gabarito → diagnóstico. **Despejo de teoria é proibido; âncora do mecanismo, não:** se este item estivesse num comentário pós-tentativa e a confusão fosse "reconsultar × guardar", um esquema de duas caixas (visão comum reexecuta / materializada guarda) via `recursos-visuais` seria bem-vindo — profundidade no ponto, sem expandir o escopo.

## Histórico de versões

| Versão | Data | Mudança |
|---|---|---|
| 1.5 | 2026-12-14 | Fricção 68 (Tributário, 3.2.2: a paráfrase do comentário criou uma exceção falsa de IPVA, causa do E34). Na anatomia do comentário, degrau do mecanismo apoiado em lista, número, prazo ou letra de dispositivo vem transcrito da fonte aberta na hora (regra na `metodo-professor`), e a regra de ouro não cria categoria; regra inegociável 10. |
| 1.4 | 2026-08-27 | Bifurcação do remédio dentro do erro de conteúdo (**D24**): *critério gerador* → compreensão, via `metodo-professor` e a fonte; *conteúdo arbitrário* → cartão de memorização, proposto pela `analise-desempenho`. Memorização é subdivisão do eixo de conteúdo, **não** uma terceira caixa de diagnóstico — o eixo do caderno segue conteúdo × técnica. Passo 2 da rotina de diagnóstico ajustado, com a trava de não transformar a bifurcação em cerimônia na tela. |
| 1.3 | 2026-08-04 | Lote B3b: hedge ("parece", "acho", "entre duas", "chutei", "por eliminação") tratado como dúvida declarada — pedir o raciocínio antes de validar, mesmo com o veredito certo; regime reforçado de confirmação para carimbo de regra já consolidada (obrigatória e contra material completo, pelo viés da regra recém-fechada); regras inegociáveis 6 ampliada e 9 nova. |
| 1.2 | 2026-07-24 | Lote B1b (pós test-drive): glosa de P1–P6 e Famílias em comentário ao aluno, com dispensa dentro do catálogo e em coluna com legenda (D19); proibição de atribuir intenção à banca em questão simulada ou sem procedência (D8); regra inegociável 8. |
| 1.1 | 2026-07-21 | Bloco A das notas de melhoria: seção "Input esperado do aluno" (nota 6); dedução × confirmação + verificação pós-escrita (nota 5); cardápio de defeitos do CEBRASPE em "assinale a correta" (nota 2); regras inegociáveis 6 e 7. |
| 1.0 | — | Versão inicial (D11): procedimento de decisão, catálogo P1–P6, diagnóstico conteúdo × pegadinha, anatomia do comentário (D13). |
