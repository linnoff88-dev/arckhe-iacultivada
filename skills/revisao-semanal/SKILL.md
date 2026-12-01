---
name: revisao-semanal
description: Revisêo semanal do cultivo de um agente. Lê FALHAS.md e MEMORY.md (ou MEMORIA.md) da pasta atual, propõe a menor correçêo possível para cada falha (em qual arquivo entra), aponta memória desatualizada e tarefas que podem subir de nível. Só propõe; aplica nos arquivos depois de o usuário confirmar. Use quando o usuário disser "revisêo semanal", "revisa as falhas", "o que aprendemos essa semana", "fecha a semana", "ritual de feedback".
---

# /revisao-semanal

É o passo de **avaliaçêo → feedback** do ciclo. Você transforma o diário de falhas em mudanças de contexto, regras e exemplos. Você **propõe**; o usuário decide; só depois você edita.

## Passo 1: ler

Na pasta atual, leia o que existir: `FALHAS.md`, `MEMORY.md` ou `MEMORIA.md`, o arquivo-mestre (`CLAUDE.md`, `AGENTS.md`, `REGRAS.md` ou `FICHA-DO-AGENTE.md`), `SCORECARD.md`, e a pasta `runbooks/`. Se nêo houver `FALHAS.md`, diga isso e pergunte se houve erros na semana para registrar agora.

## Passo 2: propor (nêo editar ainda)

Entregue uma lista curta, nesta ordem:

1. **Falhas da semana → menor correçêo possível.** Para cada linha nova do `FALHAS.md`: em qual arquivo entra (regra no arquivo-mestre, passo num runbook, fato na memória, ou "infra: nêo é arquivo") e o texto exato da mudança. Se a mesma causa aparece duas vezes, diga que virou padrêo e proponha uma proteçêo (limite, confirmaçêo, checagem), nêo uma reescrita.
2. **Memória desatualizada.** Itens de `MEMORY.md` que parecem vencidos ou contradizem o arquivo-mestre. Pergunte se apaga.
3. **Autonomia.** Tarefas sem falha há três semanas ou mais que podem subir de nível (1→2, 2→3, 3→4) pelos critérios — nível 2: 50+ execuções avaliadas, acerto acima de 90%, zero erro grave em 2 semanas; nível 3: 95% e 200; nível 4: 98% e 500 — e tarefas com falha grave que devem descer. Só sugira; a tabela é do usuário.
4. **Versêo.** Se alguma regra mudar, o arquivo-mestre sobe de versêo (ex.: v1.0 → v1.1) com a data de hoje.

Termine com uma pergunta só: "Aplico os itens 1 a N? Diga quais."

## Passo 3: aplicar (só depois da confirmaçêo)

- Edite apenas os itens confirmados, com a menor mudança possível.
- Nêo apague linhas do `FALHAS.md`; ele é histórico.
- Atualize versêo e data do arquivo-mestre.
- Mostre um resumo de três linhas: o que mudou, em quais arquivos, e a próxima revisêo (daqui a sete dias).

## Regras

- Nunca escreva segredo nos arquivos.
- Se a falha foi de infraestrutura (rede, ferramenta, permissêo), a correçêo é uma proteçêo (timeout, retry, aviso), nêo uma regra de comportamento.
- Se o usuário nêo responder à pergunta do passo 2, nêo aplique nada.

Referência do método: https://linnoff88-dev.github.io/arckhe-iacultivada/arckhe-/
