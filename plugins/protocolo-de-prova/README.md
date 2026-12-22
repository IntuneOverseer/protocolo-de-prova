# Protocolo de Prova (plugin) / Proof Protocol (plugin)

**Sem prova não avança. Sem contraprova não fecha.** / **No proof, no progress. No counter-proof, no closure.**

PT: Este plugin traz a skill `protocolo-de-prova`, um método em texto para diagnosticar problemas técnicos complexos com evidência: portões G0 a G7, no mínimo três hipóteses em camadas distintas, rollback escrito antes de alterar, contraprova antes de fechar e um portão de autorização antes de desenvolvimento ou engenharia reversa. O assistente passa a usar o método sozinho quando o pedido envolve diagnóstico, causa raiz, chamado ou engenharia reversa autorizada.

EN: This plugin ships the `protocolo-de-prova` skill, a text method for diagnosing complex technical problems with evidence: gates G0 to G7, at least three hypotheses in distinct layers, a rollback written before any change, counter-proof before closure, and an authorization gate before development or reverse engineering. The assistant applies the method on its own when a request involves diagnosis, root cause, tickets or authorized reverse engineering.

## Instalar / Install (Claude Code)

```
/plugin marketplace add IntuneOverseer/protocolo-de-prova
/plugin install protocolo-de-prova@protocolo-de-prova
```

## claude.ai

PT: baixe o arquivo `protocolo-de-prova-skill-vX.Y.Z.skill` na página de Releases e envie em Configurações, Capacidades, Skills. A disponibilidade depende do seu plano e da sua organização.
EN: download `protocolo-de-prova-skill-vX.Y.Z.skill` from the Releases page and upload it under Settings, Capabilities, Skills. Availability depends on your plan and organization.

## Sem instalar / Without installing

Cole `PROTOCOLO-DE-PROVA.md` (PT) ou `PROOF-PROTOCOL.md` (EN), que estão em `skills/protocolo-de-prova/references/`, nas instruções do seu assistente. / Paste `PROTOCOLO-DE-PROVA.md` (PT) or `PROOF-PROTOCOL.md` (EN), found in `skills/protocolo-de-prova/references/`, into your assistant's instructions.

## Status

Rascunho 0.3: a eficácia ainda não foi medida em casos reais, e retorno é bem-vindo. / Draft 0.3: effectiveness has not yet been measured in real cases; feedback is welcome.

Projeto / Project: https://github.com/IntuneOverseer/protocolo-de-prova · Licença / License: MIT
