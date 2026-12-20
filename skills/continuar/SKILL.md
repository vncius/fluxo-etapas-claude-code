---
name: continuar
description: Encerra a rodada do /etapas e gera o prompt de continuação.
disable-model-invocation: true
allowed-tools: Bash(git status *) Bash(git add *) Bash(git commit *) Bash(git log *)
---

# Encerrar rodada do orquestrador

Se não houver `PROGRESSO.md` na raiz do projeto nem um fluxo /etapas em andamento nesta sessão, diga "Nenhum fluxo /etapas ativo para continuar." e pare.

Caso contrário, faça agora a passagem de bastão, mesmo que o limite de contexto não tenha sido atingido. Se o plano já estiver concluído, diga isso, mas faça o commit e gere o prompt mesmo assim (a próxima tarefa fica "nenhuma: revisar pendências").

<!-- Mesmo procedimento de skills/etapas/modelos/continuacao.md: mantenha os dois iguais. -->
Siga estes passos em ordem:

1. **Feche a etapa em andamento com segurança.** Se uma sessão ou subagente de etapa está rodando, espere a nota de retorno. Não inicie etapa nova. Atualize o `PROGRESSO.md` (tarefa atual, estado parcial, decisões, pendências, último status do revisor).
2. **Commit, sem push.** Rode `git status`. Se houver mudanças, faça `git add` dos arquivos do trabalho (nunca segredos como `.env` ou credenciais) e `git commit -m "etapas: rodada #N — <resumo do que foi feito>"`. Nunca faça push. Se o projeto não for repositório git, avise e pule este passo.
3. **Responda em destaque:**

   > ⚠️ **Limite de contexto do orquestrador atingido.** Abra uma nova sessão e cole o prompt abaixo para continuar.

   (Se foi o usuário quem chamou /continuar antes do limite, use: "⚠️ **Rodada do orquestrador encerrada.** Abra uma nova sessão e cole o prompt abaixo para continuar.")
4. **Gere o prompt de continuação** num único bloco de código, autossuficiente, com no máximo ~40 linhas, neste formato:

```
Orquestrador #<N+1> — continuação do fluxo /etapas

OBJETIVO DO PROJETO
<2–3 linhas>

COMO COMEÇAR
1. Acione /fluxo-etapas:etapas (skill "etapas").
2. Leia PROGRESSO.md e o plano que ele aponta na linha "Plano:" antes de qualquer ação.
3. Confirme em 3–5 linhas o que entendeu do PROGRESSO.md e só então siga.

PRÓXIMA TAREFA
Tarefa <N>: <título> — começar pelo agente <arquiteto|implementador|revisor>
<estado parcial, se houver, em 1–2 linhas>

DECISÕES E RESTRIÇÕES (não perder)
- <item>

BLOQUEIOS CONHECIDOS
- <item ou "nenhum">

Último commit: <hash curto> — <mensagem>
```
