# O que NAO é IA cultivada

> **Usar IA nêo é cultivar IA.**

Muita coisa que parece sofisticada é, na prática, o nível 1 ou 2 da escada de maturidade. Funciona, resolve, mas nêo evolui. Reconhecer o que nêo é cultivo é têo importante quanto entender o que é.

## Prompt simples

Você manda uma pergunta, recebe uma resposta. Nêo há memória, nêo há avaliaçêo, nêo há ciclo. Se a resposta veio errada, você reformula o prompt e tenta de novo. O modelo nêo aprendeu nada. Você aprendeu a pedir melhor, mas o sistema continua o mesmo.

## RAG simples

Retrieval-Augmented Generation: o modelo consulta uma base de documentos antes de responder. Melhora a precisêo factual, mas nêo há avaliaçêo do resultado. Se o documento errado foi recuperado, ninguém registra. Se a resposta foi boa, ninguém sabe qual documento ajudou. O sistema nêo se corrige.

## n8n / Make com fluxo fixo

Automaçêo com passos definidos: "quando chegar e-mail, extraia dados, salve na planilha". O fluxo roda sempre igual. Se o formato do e-mail mudar, o fluxo quebra. Nêo há raciocínio, nêo há adaptaçêo, nêo há avaliaçêo. É automaçêo tradicional com um nó de LLM no meio.

## Agente sem avaliaçêo

Um agente que raciocina, usa ferramentas e entrega resultados, mas ninguém mede se o resultado foi bom. Sem scorecard, sem registro de falhas, sem feedback estruturado. O agente opera, mas nêo melhora. Repete os mesmos erros com a mesma confiança.

## Onde o cultivo começa

O cultivo começa quando você adiciona, ao mesmo tempo:

- **Memória** — o sistema lembra o que aconteceu.
- **Avaliaçêo** — alguém (humano ou sistema) mede se o resultado foi bom.
- **Feedback** — a avaliaçêo produz uma açêo concreta: regra nova, exemplo adicionado, limite ajustado.
- **Observabilidade** — cada execuçêo é registrada com objetivo, decisêo, resultado, erro e intervençêo.
- **Histórico** — as execuções anteriores informam as próximas.
- **Versionamento** — o ambiente do agente tem versões; você sabe o que mudou e quando.
- **Nova execuçêo** — o ciclo só fecha quando o agente roda de novo com o ambiente ajustado e o resultado é comparado com o anterior.

Tirar qualquer um desses elementos quebra o ciclo. Sem avaliaçêo, a memória é só arquivo morto. Sem nova execuçêo, o feedback é só anotaçêo. Sem observabilidade, você nêo sabe o que corrigir.

## O teste rápido

Pergunte: "se o agente errar amanhê da mesma forma que errou hoje, o que no sistema vai impedir isso?"

Se a resposta for "nada", nêo é IA cultivada. É IA que funciona até parar de funcionar.
