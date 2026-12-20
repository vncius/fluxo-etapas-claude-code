---
name: continuar
description: Encerra a rodada do /etapas e gera o prompt de continuação.
disable-model-invocation: true
allowed-tools: Bash(git status *) Bash(git add *) Bash(git commit *) Bash(git log *)
---

# Encerrar rodada do orquestrador

Se não houver `PROGRESSO.md` na raiz do projeto nem um fluxo /etapas em andamento nesta sessão, diga "Nenhum fluxo /etapas ativo para continuar." e pare.

Caso contrário, faça agora a passagem de bastão, mesmo que o limite de contexto não tenha sido atingido: leia e siga `${CLAUDE_PLUGIN_ROOT}/skills/etapas/modelos/continuacao.md`.
