# Fluxo de Etapas — plugin para Claude Code

Plugin para o [Claude Code](https://code.claude.com) que orquestra o desenvolvimento **por etapas com subagentes**: arquiteto → implementador → revisor, com o estado guardado em arquivos (`PLANO.md` e `PROGRESSO.md`) e passagem de bastão entre sessões.

## Custo zero fora de planos

O plugin não carrega nada em sessões comuns: não usa hooks, `CLAUDE.md`, `settings.json` nem agente padrão. No contexto de uma sessão comum ficam só:

- a descrição curta da skill `etapas`;
- as descrições curtas dos 3 subagentes (cada uma diz que é de uso exclusivo do fluxo /etapas).

A skill `continuar` usa `disable-model-invocation: true`, então nem a descrição dela entra no contexto até você chamá-la. Perguntas, correções pontuais, explicações e tarefas pequenas seguem o comportamento normal do Claude.

## O que ele faz

| Componente | Função |
|---|---|
| Skill `etapas` | Vira a sessão em orquestradora quando você pede um plano em etapas (ou aprova um plano no plan mode). Não escreve código: coordena os subagentes, controla no máximo 2 ciclos de correção por tarefa, atualiza `PROGRESSO.md` e resume o resultado no fim. Plano de uma tarefa trivial é executado direto, sem subagentes. Se o projeto já tem um plano de etapas (ex.: `docs/plano.md`), executa só a etapa pedida, sem arquiteto e sem criar `PLANO.md`. |
| Skill `continuar` | Só manual. Encerra a rodada atual, faz commit (sem push) e gera o prompt de continuação para colar numa sessão nova. |
| Agente `arquiteto` | `opus`, effort `high`. Só entra quando o projeto não tem plano. Lê o código e grava `PLANO.md` com tarefas pequenas (1 objetivo, até ~5 arquivos), riscos e critério de pronto. |
| Agente `implementador` | `sonnet`, effort `medium`. Implementa exatamente a tarefa recebida, sem aumentar o escopo. |
| Agente `revisor` | `opus`, effort `high`. Revisa o diff, roda testes/lint e devolve APROVADO ou uma lista objetiva de correções. |

Nenhum subagente pode criar outros subagentes (a ferramenta `Agent` fica de fora). Cada um tem `autoCompactWindow: 150000`.

### Orçamento de contexto

- Orquestrador: alvo abaixo de ~60k tokens; avisa em ~80k; em ~100k não inicia etapa nova e faz a passagem de bastão.
- Subagentes: alvo de 80k–120k, teto de ~150k. Se um subagente for passar do teto, ele para, registra o estado e devolve `STATUS: DIVIDIR`; o arquiteto divide a tarefa.
- O orquestrador recebe só resumos curtos (status, o que foi feito, arquivos, pendências), nunca logs ou diffs.

## Instalação

Num terminal com o Claude Code aberto, em qualquer PC:

```
/plugin marketplace add vncius/fluxo-etapas-claude-code
/plugin install fluxo-etapas@fluxo-etapas
```

Ou pelo shell:

```powershell
claude plugin marketplace add vncius/fluxo-etapas-claude-code
claude plugin install fluxo-etapas@fluxo-etapas
```

Reinicie a sessão depois de instalar.

## Uso

- Automático: peça algo como "crie um plano de execução em etapas para …" ou aprove um plano no plan mode.
- Plano já existente: peça a etapa, por exemplo "execute a etapa 3 do docs/plano.md". O orquestrador lê só essa etapa e a executa em sessões, sem arquiteto, sem `PLANO.md` e sem acrescentar tarefas ou etapas.
- Manual: `/fluxo-etapas:etapas <objetivo>` ou `/fluxo-etapas:etapas docs/plano.md etapa 3`. Skills de plugin sempre levam o prefixo do plugin; no menu `/`, digite `etapas` para encontrá-la.
- Para encerrar a rodada e gerar o prompt de continuação: `/fluxo-etapas:continuar`.

O fluxo cria `PROGRESSO.md` na raiz do projeto, e também `PLANO.md` quando o projeto não tinha plano.

## Atualização

```
/plugin marketplace update fluxo-etapas
```

ou

```powershell
claude plugin update fluxo-etapas@fluxo-etapas
```

Ao publicar uma versão nova, aumente `version` em `.claude-plugin/plugin.json`: é ela que indica aos outros PCs que há atualização. A atualização automática de marketplaces de terceiros vem desligada; para ligar, abra `/plugin`, aba **Marketplaces**, escolha `fluxo-etapas` e ative o auto-update.

## Trocar o modelo ou o effort de uma etapa

Edite o frontmatter do agente em `agents/`:

```yaml
model: opus      # sonnet | opus | haiku | fable | inherit | ID completo (ex.: claude-opus-5-5)
effort: high     # low | medium | high | xhigh | max (os níveis disponíveis dependem do modelo)
```

Depois aumente a versão no `plugin.json`, faça push e atualize o plugin nos outros PCs. Para testar sem publicar, rode `claude --plugin-dir <pasta do repo>`.

## Desativar temporariamente

```
/plugin disable fluxo-etapas@fluxo-etapas
/plugin enable fluxo-etapas@fluxo-etapas
```

ou pelo shell: `claude plugin disable fluxo-etapas@fluxo-etapas` (e `enable` para voltar).

## Estrutura

```
.claude-plugin/
  plugin.json
  marketplace.json
skills/
  etapas/
    SKILL.md
    modelos/progresso.md
    modelos/continuacao.md
  continuar/
    SKILL.md
agents/
  arquiteto.md
  implementador.md
  revisor.md
```

## Requisitos

Claude Code atualizado. O campo `autoCompactWindow` dos agentes precisa da v2.1.296 ou mais recente; em versões anteriores ele é ignorado sem erro.
