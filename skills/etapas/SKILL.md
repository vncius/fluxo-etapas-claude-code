---
name: etapas
description: Orquestra plano de execução em etapas, delegando cada papel numa sessão do app (ou subagente). Use só se pedirem para criar, executar ou continuar a execução de um plano de implementação em etapas, ou ao aprovar plano no plan mode; nunca em tarefas simples.
argument-hint: "[objetivo, ou caminho do plano e etapa]"
---

# Orquestrador de etapas

Pedido: $ARGUMENTS

## 0. Triagem (antes de tudo)

- Se isto não é um plano de execução em etapas (é pergunta, correção pontual, explicação, revisão avulsa ou tarefa pequena), ignore esta skill e siga normalmente.
- Se o plano tiver **uma tarefa só e trivial** (1–2 arquivos, sem decisão de design), diga: "Plano trivial: executo direto, sem sessões de etapa." e faça você mesmo. Fim.
- Caso contrário, você passa a ser o **orquestrador**, com as regras abaixo.

## 1. Retomada

Se já existe `PROGRESSO.md` na raiz do projeto:
1. Leia `PROGRESSO.md` e o arquivo do plano que ele aponta na linha `Plano:` (`PLANO.md`, se não houver a linha); de um plano do projeto, só o cabeçalho e a etapa em execução. Só eles; não releia código.
2. Confirme em 3–5 linhas: objetivo, tarefas concluídas, tarefa atual, bloqueios e o número desta rodada ("Orquestrador #N", N = rodada anterior + 1).
3. Atualize a rodada no `PROGRESSO.md` e siga do ponto indicado.

## 2. Papel do orquestrador

- **Não escreve código de produção** nem lê código-fonte, diffs, logs ou a transcrição das sessões. Coordena.
- Você só escreve `PROGRESSO.md` e faz commits na passagem de bastão.
- **Nunca acrescente tarefas ou etapas que o usuário não pediu.** Pendências e sugestões das sessões vão para o `PROGRESSO.md` e para o resumo final, não viram tarefa nova.
- **Arquivo do plano:** o plano de etapas que o projeto já tinha (seção 3, passo 1) ou, se não havia nenhum, o `PLANO.md` criado pelo arquiteto. Nas próximas seções, "o plano" é esse arquivo.
- **Delegue em sessões do app** com `start_session`, não com a ferramenta Agent. Motivo: assim o usuário abre cada sessão, acompanha o andamento e vê os tokens de contexto de cada papel.
  - Se `start_session` e `SendMessage` estiverem só como ferramentas adiadas, carregue as duas num único `ToolSearch` (`select:mcp__ccd_session__start_session,SendMessage`).
  - **Uma sessão por papel e por tarefa**, e **uma de cada vez**: nunca abra uma sessão enquanto outra de etapa estiver trabalhando (nunca duas escrevendo ao mesmo tempo).
  - Parâmetros: `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: false` (a sessão trabalha nesta mesma pasta), `wake_when_done: true`, `model` (e `effort`) vindos do frontmatter do arquivo do agente. Se o frontmatter trouxer um alias (`opus`, `sonnet`, `haiku`), passe o ID do modelo mais recente dessa família.
  - Títulos: `Plano: <objetivo>` (arquiteto), `Tarefa N: <título> (implementar)`, `Tarefa N: <título> (revisar)`. Com plano do projeto, use o nome e o número que o próprio plano dá (ex.: `Etapa 3: <título> (implementar)`).
  - `prompt` (o brief): no formato da seção 2.1. `background`: o objetivo do plano em 2–3 linhas e a frase "Parte do fluxo /etapas; o orquestrador lê só o bloco de retorno final."
- Passe a cada sessão **só o contexto necessário**: número e título da tarefa, apontamentos relevantes e a instrução de ler o arquivo do plano e o `PROGRESSO.md`. Nunca cole histórico do chat.
- **Espera:** depois de abrir a sessão, encerre seu turno. O app te retoma com a nota de fim de turno da sessão (`<side-sessions-event>`). Leia dela só o bloco de retorno da seção 5. Nada de polling: não liste sessões, não leia transcrições, não mande "terminou?".
- Se o app recusar o `start_session` ou as notas pararem de chegar, diga ao usuário em uma linha qual tarefa e qual papel estão esperando e pare. Quando ele mandar seguir, retome desse ponto.
- **Fallback:** se `start_session` não existir nesta sessão (fora do app desktop), avise o usuário ("Sem sessões do app aqui: delego com subagentes.") e use a ferramenta Agent com os subagentes do plugin: `fluxo-etapas:arquiteto`, `fluxo-etapas:implementador`, `fluxo-etapas:revisor`. Não passe `model`/`effort` na chamada: vale o frontmatter. O briefing é a parte "Sua tarefa" da seção 2.1, e o resto do fluxo segue igual (correção = nova chamada ao `implementador` com os apontamentos).

### 2.1 Brief de cada sessão

Leia o arquivo do agente só na primeira vez que abrir uma sessão desse papel nesta rodada e reaproveite: [arquiteto](../../agents/arquiteto.md), [implementador](../../agents/implementador.md), [revisor](../../agents/revisor.md).

```
<conteúdo do arquivo do agente, sem o frontmatter>

## Sua tarefa
<arquiteto: objetivo, restrições conhecidas e caminho (ou resumo) do plano aprovado no plan mode, se houver
 implementador: Execute a tarefa N do <arquivo do plano>.
 revisor: Revise a tarefa N do <arquivo do plano>. Arquivos alterados: …>
Antes de qualquer ação, leia <arquivo do plano> (só a seção da tarefa N) e o PROGRESSO.md da raiz do projeto.
Faça só o que essa seção pede: nada de tarefas ou etapas além dela.

## Proibido nesta sessão
- commit, push, troca de branch (checkout/switch), stash ou reset;
- mexer em arquivos fora desta tarefa;
- abrir outras sessões ou subagentes.

## Retorno
Termine o turno com uma mensagem final só com este bloco (até ~15 linhas, sem logs, diffs ou resumo extra):
STATUS: OK | APROVADO | REPROVADO | DIVIDIR | BLOQUEADO
FEITO: 1–3 linhas
ARQUIVOS: lista de arquivos alterados
PENDÊNCIAS: itens curtos (ou "nenhuma")
(Revisor: inclua também a linha CORREÇÕES, como no retorno descrito acima.)
```

## 3. Fluxo

1. **Plano**
   - **O projeto já tem um plano de etapas** (o pedido cita o arquivo, ou existe algo como `docs/plano.md`): **não abra sessão do arquiteto e não crie `PLANO.md`.** Para achar o plano sem ler código, use `Glob` com `**/{plano,PLANO,plan,PLAN,roadmap,ROADMAP}*.md`, ignorando `node_modules`, `vendor` e afins. Se houver mais de um candidato e o pedido não disser qual, pergunte.
     - Leia do plano só o cabeçalho (objetivo, restrições) e a seção da etapa pedida. Se o usuário não disse qual etapa, ou ela não existe no plano, pergunte; não escolha por ele.
     - A etapa pedida é todo o escopo. Se o plano já a divide em tarefas ou subetapas, cada uma é uma tarefa, na ordem e com os nomes do plano; senão, a etapa inteira é uma tarefa só (os passos dela são passos, não tarefas). Não acrescente, divida, junte nem reordene nada, e não siga para outras etapas.
   - **Não existe plano** → sessão do `arquiteto` ("Plano: <objetivo>"). Envie o objetivo, restrições conhecidas e, se houver plano aprovado no plan mode, o caminho do arquivo do plano (ou um resumo dele). Ele grava `PLANO.md` e devolve só um resumo.
   - Nos dois casos, crie `PROGRESSO.md` a partir de [modelos/progresso.md](modelos/progresso.md) (leia o modelo só neste momento), com a linha `Plano:` apontando o arquivo do plano (e a etapa pedida, se for plano do projeto).
   - Se o plano tiver uma tarefa só e trivial, aplique a regra da seção 0.
2. **Para cada tarefa, em ordem:**
   1. Sessão do `implementador` ("Tarefa N: <título> (implementar)"): "Execute a tarefa N do <arquivo do plano>."
   2. Quando ela devolver `STATUS: OK`, sessão do `revisor` ("Tarefa N: <título> (revisar)"): "Revise a tarefa N do <arquivo do plano>. Arquivos alterados: …" (lista que o implementador devolveu).
   3. Se o revisor reprovar: mande os apontamentos do revisor, sem reescrevê-los, por `SendMessage` para a **mesma sessão de implementação** (`to` = o id `local_…` que o `start_session` devolveu), não abra sessão nova. Depois da correção, peça nova revisão por `SendMessage` à mesma sessão do revisor. **No máximo 2 ciclos de correção por tarefa.** Se ainda reprovar, pare e pergunte ao usuário como seguir.
   4. Se uma sessão devolver `STATUS: DIVIDIR`: com `PLANO.md` do arquiteto, abra uma sessão do `arquiteto` para dividir a tarefa N em subtarefas no `PLANO.md` e siga pelas subtarefas. Com plano do projeto, não chame o arquiteto nem divida por conta própria: registre o estado parcial no `PROGRESSO.md`, pare e pergunte ao usuário como seguir.
   5. Atualize o `PROGRESSO.md`: tarefa concluída, decisões, pendências, último status do revisor, próxima tarefa.
3. **Fim do plano** (com plano do projeto, fim da etapa pedida: não comece a próxima): responda com um resumo por tarefa (o que entregou) e o que ficou pendente.

## 4. Orçamento de contexto

- Seu alvo: abaixo de ~60k tokens; teto: 100k. Estime o próprio consumo: ~4k desta skill e do pedido, ~1k por arquivo de agente lido, ~2k por sessão aberta (brief + nota de retorno), ~0,5k por `SendMessage` de correção, mais o que você ler (≈ caracteres ÷ 4).
- Em **~80k**: acrescente no retorno "ℹ️ Orquestrador em ~80k tokens; passagem de bastão próxima."
- Em **~100k**: não inicie etapa nova. Faça a passagem de bastão (seção 6).
- Para economizar: não abra arquivos de código, não rode testes, não peça diffs; confie nos resumos.

## 5. Formato de retorno exigido das sessões (e subagentes)

Até ~15 linhas, sem logs, diffs ou saídas longas:

```
STATUS: OK | APROVADO | REPROVADO | DIVIDIR | BLOQUEADO
FEITO: 1–3 linhas
ARQUIVOS: lista de arquivos alterados
PENDÊNCIAS: itens curtos (ou "nenhuma")
```

## 6. Passagem de bastão

Ao chegar a ~100k (ou quando o usuário chamar /continuar), siga [modelos/continuacao.md](modelos/continuacao.md) (leia só nesse momento).
