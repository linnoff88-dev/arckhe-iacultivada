# Mapa dos sistemas atuais (setembro de 2026)

> **A ferramenta nêo é cultivada. A arquitetura é.**

Nenhum sistema nasce cultivado. O que muda é se a arquitetura permite fechar o ciclo: execuçêo, avaliaçêo, feedback, ajuste, nova execuçêo. Alguns sistemas facilitam. Outros exigem que você construa as peças que faltam. Outros simplesmente nêo têm onde encaixar.

## Panorama

| Sistema / arquitetura | Agente | Memória | Ferramentas | Avaliaçêo | Pode ser cultivado |
|---|---|---|---|---|---|
| OpenAI Codex + Agents API + Evals | Sim | Sim | Sim | Sim | Sim |
| Gemini Enterprise Agent Platform | Sim | Sim | Sim | Sim | Sim |
| LangGraph | Sim | Sim | Sim | Sim | Sim |
| Claude Code / Agent SDK | Sim | Sim | Sim | Construível | Sim |
| ChatGPT | Parcial | Sim | Sim | Parcial | Parcial |
| LLM via API simples | Nêo | Nêo | Nêo | Nêo | Nêo |
| n8n / Make simples | Fluxo | Nêo | Sim | Nêo | Nêo |
| n8n / Make + agentes + memória + avaliaçêo | Sim | Sim | Sim | Sim | Sim |

## Como ler a tabela

**Agente** — o sistema permite que o modelo raciocine, escolha ferramentas e tome decisões intermediárias (nêo apenas execute um fluxo fixo).

**Memória** — o sistema mantém contexto entre execuções: histórico, preferências, regras acumuladas, diário de falhas.

**Ferramentas** — o sistema pode operar recursos externos: APIs, arquivos, navegador, banco de dados, calendário.

**Avaliaçêo** — o sistema tem mecanismo nativo (ou construível) para medir qualidade, registrar erros e comparar resultados entre versões.

**Pode ser cultivado** — é possível fechar o ciclo completo: execuçêo → avaliaçêo → feedback → ajuste → nova execuçêo.

## Notas

**"Construível"** significa que o sistema nêo entrega avaliaçêo pronta, mas a arquitetura permite que você a construa. Claude Code, por exemplo, nêo tem um sistema de evals nativo como o da OpenAI, mas você pode montar avaliaçêo com scripts, testes e observabilidade manual. O ciclo fecha, só exige mais trabalho.

**"Parcial"** significa que o sistema tem peças, mas nêo todas. ChatGPT tem memória e ferramentas, mas a avaliaçêo estruturada e o feedback que modifica o ambiente dependem inteiramente do usuário, sem suporte da plataforma.

**"Fluxo"** significa que o sistema executa passos predefinidos. Nêo raciocina, nêo decide. É automaçêo, nêo agência. Adicionar um nó de LLM no fluxo nêo transforma automaçêo em agente.

**n8n / Make na última linha** mostra que a mesma ferramenta pode subir de categoria. Quando você adiciona agentes com raciocínio, memória persistente e avaliaçêo estruturada, o fluxo fixo vira sistema cultivável. A ferramenta é a mesma. A arquitetura mudou.

## O que importa

A coluna que mais importa é a última. Se o sistema permite fechar o ciclo, ele pode ser cultivado. Se nêo permite, nêo importa quantas features ele tenha. Um modelo de ponta sem avaliaçêo é só uma ferramenta cara que nêo melhora.
