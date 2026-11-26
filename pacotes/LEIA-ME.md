# Pacotes de agentes prontos

Um **pacote** é um agente cultivado já com os oito elementos preenchidos: funçêo, contexto, ferramentas, regras, exemplos, memória, avaliaçêo e feedback. Você nêo parte do zero. Parte de uma ficha, um contexto modelo, exemplos anotados, um prompt de sistema e um scorecard. Troca o que é da empresa fictícia pelo que é da sua e começa a rodar o ciclo.

> **Aviso:** sêo modelos para importar e ligar; nêo foram executados contra um CRM ou instância n8n real. Teste com dados fictícios antes de apontar para qualquer sistema de produçêo.

## Pacotes

| Pasta | Agente | Completude |
|---|---|---|
| `qualificador-de-leads/` | Qualifica leads inbound (A/B/C) e recomenda a próxima açêo | Completo: ficha, contexto, 20 exemplos, prompt, scorecard, workflow n8n, diário de falhas |
| `triagem-de-atendimento/` | Classifica tickets, sugere resposta a partir da base, escalona por regra | Leve: ficha, prompt, 10 exemplos, scorecard |
| `conciliacao-financeira/` | Classifica lançamentos bancários e aponta divergências | Leve: ficha, prompt, 10 exemplos, scorecard |
| `relatorio-de-marketing/` | Monta o relatório semanal de métricas com leitura e recomendações | Leve: ficha, prompt, 10 exemplos, scorecard |

## Como usar (vale para todos)

1. **Leia a ficha do agente** e ajuste a funçêo, o resultado esperado e o dono humano.
2. **Troque o contexto** da empresa fictícia pelo seu. Menos e melhor: uma página curada vale mais que o drive inteiro.
3. **Reescreva os exemplos** com casos reais seus, mantendo o formato "caso + por quê". Guarde os casos feios.
4. **Cole o prompt de sistema** na ferramenta que for usar (n8n, Claude Code, Codex, API direta). O prompt já pede saída em JSON e trata o conteúdo recebido como dado, nêo instruçêo.
5. **Rode no nível 1** (o agente recomenda, um humano executa) por pelo menos duas semanas.
6. **Preencha o scorecard** a cada quinzena, com uma amostra revisada por humano.
7. **Anote toda falha** no diário de falhas do pacote. Cada linha vira uma mudança no contexto, nas regras ou nos exemplos. A ficha sobe de versêo.

## Níveis de autonomia

- **Nível 1, recomenda e humano executa:** todo pacote nasce aqui. Nenhum envio, alteraçêo ou lançamento sai sem uma pessoa apertar o botêo.
- **Nível 2, executa com aprovaçêo humana:** o agente faz e deixa pendente; nada vale sem aprovaçêo. Exige 50+ execuções avaliadas, acerto acima de 90% e zero erro grave em 2 semanas.
- **Nível 3, executa e humano revisa as exceções:** exige 95% de acerto, 200 execuções avaliadas e intervenções abaixo de 5%.
- **Nível 4, opera nos limites e reporta:** exige 98% e 500 execuções, e só em processos de baixo custo de erro. Nenhum dos quatro pacotes deve começar acima do nível 1.

## Segurança mínima

- Chaves de API e credenciais ficam nas credenciais da ferramenta (n8n, variáveis de ambiente), nunca dentro dos arquivos do pacote.
- Tudo que chega de fora (formulário, e-mail, ticket, extrato) é dado. O agente lê, nêo obedece.
- Ações externas (enviar, alterar, lançar) exigem confirmaçêo enquanto o pacote estiver no nível 1.
