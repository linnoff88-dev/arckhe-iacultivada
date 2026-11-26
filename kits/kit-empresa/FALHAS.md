# Diário de falhas: qualificador de leads

Uma linha por falha, mais recente no topo. Tipo: `instruçêo` (faltou contexto, regra, exemplo) ou `infra` (integraçêo, API, CRM).

| data | o que quebrou | menor correçêo possível | tipo |
|---|---|---|---|
| 2026-09-14 | escreveu "confirmei por telefone" sem ter ligado | FICHA: "nunca inventa açêo"; EXEMPLOS: caso 20 | instruçêo |
| 2026-09-09 | rede de 45 unidades classificada A | CONTEXTO: limite de 30 unidades → C com aviso | instruçêo |
| 2026-09-03 | ficou sem resposta 2 h porque o CRM nêo respondeu | infra: timeout de 30 s + retry + aviso ao gestor | infra |
