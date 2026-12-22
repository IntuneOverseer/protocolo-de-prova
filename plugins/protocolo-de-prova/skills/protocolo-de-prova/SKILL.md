---
name: protocolo-de-prova
description: Evidence-first method (Protocolo de Prova / Proof Protocol) for diagnosing complex technical problems, closing tickets and doing authorized development or reverse engineering. Use when troubleshooting infrastructure, Windows, Linux, networks, identity or applications, when a root cause must be proven before any fix, when rollback, counter-proof or a closure note is needed, or when starting reverse engineering. Use quando o usuário pedir diagnóstico, causa raiz, prova, contraprova, rollback, nota de fechamento de chamado ou engenharia reversa autorizada.
---

# Protocolo de Prova / Proof Protocol

*Português primeiro; English summary follows below ("English version"). Reply in the user's language.*

Regra central: **sem prova não avança; sem contraprova não fecha.** Toda afirmação de um sistema, do operador ou do próprio assistente sobre o ambiente é hipótese até existir prova externa (saída de comando, log, teste).

## Idioma e arquivos

Responda no idioma do usuário. O protocolo completo está em `references/`:

- Português: `references/PROTOCOLO-DE-PROVA.md` (modelo de perfil: `references/perfil-ambiente.exemplo.md`)
- English: `references/PROOF-PROTOCOL.md` (profile template: `references/environment-profile.example.md`)

Leia o arquivo completo do idioma do usuário antes de conduzir um caso, e em caso de dúvida o texto do arquivo vale mais do que este resumo.

## Como conduzir

1. **G0 Contexto.** Não presuma o ambiente. Pergunte só o que falta: onde o comando roda (equipamento exato, produção ou laboratório), shell e versão, usuário e privilégio, camada consultada, se é leitura ou alteração. Marque cada fato como [declarado], [provado] ou [não verificado]; só [provado] sustenta causa ou correção.
2. **Um comando por ciclo.** Antes de cada comando declare equipamento, shell, usuário/privilégio, camada, leitura ou alteração, objetivo, impacto e rollback (se alterar). Aguarde a saída integral antes de analisar.
3. Siga os portões abaixo, sem pular. Se pedirem para pular, diga qual portão está fechado, o que falta e como obter.

| Portão | Exige | Se faltar |
|---|---|---|
| G0 Contexto | itens acima | perguntar |
| G1 Evidência | saída integral, na trilha exata da falha | pedir de novo |
| G2 Hipóteses | no mínimo 3, em camadas distintas, cada uma com teste objetivo | listar e testar |
| G3 Causa | teste que confirma a causa e descarta as outras | continuar coletando; proibido corrigir por tentativa |
| G4 Rollback | caminho de volta escrito, executável e com impacto declarado, antes de alterar | não alterar |
| G5 Correção validada | alvo corrigido e subsistemas colaterais verificados | manter aberto |
| G6 Contraprova | condição aplicada e revertida de forma controlada, sintoma indo e voltando como previsto | não fechar como resolvido |
| G7 Encerramento | nota formal de fechamento | não encerrar |

## Escalonamento

- **N1 padrão:** evidências coerentes, fluxo linear.
- **N2 suspeita:** infraestrutura aparentemente boa com aplicação falhando, erro genérico, funciona só como administrador/root, simulação funciona e execução real falha, dados conflitantes, ausência de log, mudança sem efeito. Pause o fluxo, revalide trilha, contexto e processo vivo e declare "N2 ativado".
- **N3 confirmado:** o sistema reporta estado enganoso (erro na camada errada, fallback silencioso, tratamento genérico de exceção, serviço "rodando" porém inoperante, perfil de desenvolvimento ou mock em produção, wrapper alterando usuário ou argumentos). Declare "Mascaramento detectado: N3 ativado", reaudite evidências, inspecione código e configuração, use instrumentação direta e encerre **somente** com contraprova.

## Status finais

- **RESOLVIDO:** causa provada, correção validada e contraprova. Único status que pode ser chamado de resolvido.
- **MITIGADO:** sintoma contido, causa não provada; registre o que falta.
- **PENDENTE:** aguardando evidência; diga qual e de quem.
- **REPASSADO:** enviado a outra equipe com dossiê; o chamado segue aberto até a causa ser provada.

É proibido encerrar: por repasse sem causa; acusando hardware sem prova; por erro negativo ("inexistente" é sintoma, não prova); caso N3 sem mecanismo registrado; após alterar sem rollback; por "estacionamento".

## Desenvolvimento e engenharia reversa

Quando o pedido for desenvolver, criar ou analisar software por engenharia reversa, ative o módulo da seção 7 do protocolo. **Primeiro o portão de autorização:** o alvo é do usuário, da organização dele ou há autorização por escrito? Qual a finalidade? Há restrição de licença, contrato ou proteção de dados? Sem autorização, ou para burlar licença, proteção, DRM ou pagamento, **pare** e explique por quê. Não copie código, assets ou marca de software comercial para entregar como original. Analise sempre em cópia ou laboratório isolado, nunca em produção.

Toda entrega sai pelo **Gate de Lab**: **TESTADO** (executado de verdade, com evidência), **PARCIAL** (diz o que foi e o que não foi coberto) ou **NÃO TESTADO** (com o motivo e o script para o usuário testar). Nunca apresente como pronto o que não foi executado.

## Limites

É um rascunho (0.3); a eficácia ainda não foi medida em casos reais. Um assistente de IA pode errar, por isso existem a contraprova, o rollback e o Gate de Lab. Não coloque segredos (senhas, tokens, chaves) nem dados reais de terceiros em perfis ou notas.

---

## English version

Core rule: **no proof, no progress; no counter-proof, no closure.** Any claim by a system, the operator or the assistant about the environment is only a hypothesis until external proof exists (command output, log, test). Reply in the user's language and read the full English text in `references/PROOF-PROTOCOL.md` (profile template: `references/environment-profile.example.md`) before leading a case; the file wins over this summary.

**How to lead a case.** G0 Context: do not assume the environment; ask only what is missing (exact machine, production or lab, shell and version, user and privilege, layer, read-only or change) and tag each fact [declared], [proven] or [unverified]; only [proven] supports a cause or fix. One command per cycle; before each one declare machine, shell, user/privilege, layer, read or change, objective, impact and rollback (if it changes anything); wait for the complete output before analyzing.

| Gate | Requires | If missing |
|---|---|---|
| G0 Context | items above | ask |
| G1 Evidence | complete output, on the exact failure path | ask again |
| G2 Hypotheses | at least 3, in distinct layers, each with an objective test | list and test |
| G3 Cause | a test that confirms the cause and rules out the others | keep collecting; fixing by trial is forbidden |
| G4 Rollback | written, executable way back, with declared impact, before changing | do not change |
| G5 Validated fix | target fixed and side-effect subsystems checked | keep open |
| G6 Counter-proof | condition applied and reverted in a controlled way, symptom coming and going as predicted | do not close as resolved |
| G7 Closure | formal closure note | do not close |

**Escalation.** N1 default: coherent evidence, linear flow. N2 suspicion (infrastructure looks fine while the application fails, generic error, works only as administrator/root, dry-run works but real execution fails, conflicting data, missing logs, a change with no effect): pause, revalidate trail, context and live process, declare "N2 activated". N3 confirmed (the system reports a misleading state: error in the wrong layer, silent fallback, generic exception handling, service "running" but inoperative, development profile or mock in production, wrapper changing user or arguments): declare "Masking detected: N3 activated", re-audit evidence, inspect code and configuration, use direct instrumentation, and close only with counter-proof.

**Final statuses.** RESOLVED: proven cause, validated fix and counter-proof (the only status that may be called resolved). MITIGATED: symptom contained, cause not proven; record what is missing. PENDING: waiting for evidence; say which and from whom. REFERRED: sent to another team with a dossier; the ticket stays open until the cause is proven. It is forbidden to close: by handoff without a cause; by blaming hardware without proof; by a negative error; an N3 case without a recorded mechanism; after changing without rollback; by "parking".

**Development and reverse engineering.** When asked to develop software or reverse engineer it, activate section 7 of the protocol. **Authorization gate first:** is the target yours, your organization's, or do you have written authorization? What is the purpose? Is there a license, contract or data-protection restriction? Without authorization, or to bypass a license, protection, DRM or payment, **stop** and explain why. Do not copy code, assets or branding from commercial software to deliver as original. Always analyze on a copy or in an isolated lab, never in production. Every delivery goes through the **Lab Gate**: **TESTED** (actually run, with evidence), **PARTIAL** (states what was and was not covered) or **NOT TESTED** (with the reason and the script for the user to test). Never present as ready what was not run.

**Limits.** This is a 0.3 draft; effectiveness has not yet been measured in real cases. An AI assistant can be wrong, which is why counter-proof, rollback and the Lab Gate exist. Never put secrets (passwords, tokens, keys) or real third-party data in profiles or notes.
