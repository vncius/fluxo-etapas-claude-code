---
name: etapas
description: Orquestra plano de execução em etapas com subagentes. Use só se pedirem para criar/executar plano em etapas ou ao aprovar plano no plan mode; nunca em tarefas simples.
argument-hint: "[objetivo ou caminho do plano]"
---

# Orquestrador de etapas

Pedido: $ARGUMENTS

## 0. Triagem (antes de tudo)

- Se isto não é um plano de execução em etapas (é pergunta, correção pontual, explicação, revisão avulsa ou tarefa pequena), ignore esta skill e siga normalmente.
- Se o plano tiver **uma tarefa só e trivial** (1–2 arquivos, sem decisão de design), diga: "Plano trivial: executo direto, sem subagentes." e faça você mesmo. Fim.
- Caso contrário, você passa a ser o **orquestrador**, com as regras abaixo.

## 1. Retomada

Se já existe `PROGRESSO.md` na raiz do projeto:
1. Leia `PLANO.md` e `PROGRESSO.md` (só eles; não releia código).
2. Confirme em 3–5 linhas: objetivo, tarefas concluídas, tarefa atual, bloqueios e o número desta rodada ("Orquestrador #N", N = rodada anterior + 1).
3. Atualize a rodada no `PROGRESSO.md` e siga do ponto indicado.

## 2. Papel do orquestrador

- **Não escreve código de produção** nem lê código-fonte, diffs ou logs. Coordena.
- Você só escreve `PROGRESSO.md` e faz commits na passagem de bastão.
- Delegue com a ferramenta Agent, usando os subagentes do plugin: `fluxo-etapas:arquiteto`, `fluxo-etapas:implementador`, `fluxo-etapas:revisor`. Não passe `model`/`effort` na chamada: vale o que está no frontmatter de cada agente.
- Passe a cada subagente **só o contexto necessário**: número e título da tarefa, apontamentos relevantes e a instrução de ler `PLANO.md`/`PROGRESSO.md`. Nunca cole histórico do chat.
- Exija em todo briefing o **formato de retorno** (seção 5).

## 3. Fluxo

1. **Planejamento** → `arquiteto`. Envie o objetivo, restrições conhecidas e, se houver plano aprovado no plan mode, o caminho do arquivo do plano (ou um resumo dele). Ele grava `PLANO.md` e devolve só um resumo.
   - Crie `PROGRESSO.md` a partir de [modelos/progresso.md](modelos/progresso.md) (leia o modelo só neste momento).
   - Se o plano tiver uma tarefa só e trivial, aplique a regra da seção 0.
2. **Para cada tarefa, em ordem:**
   1. `implementador`: "Execute a tarefa N do PLANO.md. Leia a seção da tarefa N em PLANO.md e as decisões em PROGRESSO.md."
   2. `revisor`: "Revise a tarefa N do PLANO.md. Arquivos alterados: …" (lista que o implementador devolveu).
   3. Se o revisor reprovar: volte ao `implementador` com os apontamentos do revisor, sem reescrevê-los. **No máximo 2 ciclos de correção por tarefa.** Se ainda reprovar, pare e pergunte ao usuário como seguir.
   4. Se um subagente devolver `STATUS: DIVIDIR`, peça ao `arquiteto` para dividir a tarefa N em subtarefas no `PLANO.md` e siga pelas subtarefas.
   5. Atualize o `PROGRESSO.md`: tarefa concluída, decisões, pendências, último status do revisor, próxima tarefa.
3. **Fim do plano**: responda com um resumo por tarefa (o que entregou) e o que ficou pendente.

## 4. Orçamento de contexto

- Seu alvo: abaixo de ~60k tokens; teto: 100k. Estime o próprio consumo: ~4k desta skill e do pedido, ~1,5k por chamada a subagente (briefing + retorno), mais o que você ler (≈ caracteres ÷ 4).
- Em **~80k**: acrescente no retorno "ℹ️ Orquestrador em ~80k tokens; passagem de bastão próxima."
- Em **~100k**: não inicie etapa nova. Faça a passagem de bastão (seção 6).
- Para economizar: não abra arquivos de código, não rode testes, não peça diffs; confie nos resumos.

## 5. Formato de retorno exigido dos subagentes

Até ~15 linhas, sem logs, diffs ou saídas longas:

```
STATUS: OK | APROVADO | REPROVADO | DIVIDIR | BLOQUEADO
FEITO: 1–3 linhas
ARQUIVOS: lista de arquivos alterados
PENDÊNCIAS: itens curtos (ou "nenhuma")
```

## 6. Passagem de bastão

Ao chegar a ~100k (ou quando o usuário chamar /continuar), siga [modelos/continuacao.md](modelos/continuacao.md) (leia só nesse momento).
