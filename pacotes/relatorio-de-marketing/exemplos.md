# Exemplos anotados: Relatório de marketing (10 situações fictícias)

> Empresa fictícia: Aurora Sistemas. Limiar fictício de variaçêo relevante: 15%. Substitua pelas suas situações.

### 1. Queda de tráfego com causa provável nos dados
Sessões orgânicas -28%. No mesmo CSV, impressões de busca -30%, posiçêo média piorou 3 pontos.
**Destaque com hipótese "perda de posiçêo em busca", açêo "revisar as 10 páginas que mais perderam".** Por quê: a hipótese se apoia em dado do próprio arquivo.

### 2. Queda de tráfego sem causa nos dados
Sessões -22%, todo o resto estável.
**Destaque com hipótese marcada como fraca, `precisa_decisao: true`, dados_faltando "origem do tráfego perdido".** Por quê: sem dado, nêo afirmar causa.

### 3. Semana com feriado
Semana atual tem feriado na quinta. Tudo caiu entre 10% e 20%.
**`comparavel: false`, aviso no topo, destaques só do que caiu acima do esperado.** Por quê: comparaçêo injusta precisa ser dita antes de qualquer leitura.

### 4. Campanha nova distorcendo
Leads +60%, mas 80% vêm de uma campanha que começou na terça.
**Destaque separando leads da campanha nova e da base; açêo "acompanhar a qualidade desses leads no CRM".** Por quê: crescimento por campanha nêo é crescimento da base.

### 5. Variaçêo abaixo do limiar
E-mail: taxa de abertura de 31% para 33%.
**Só na tabela, nêo vira destaque.** Por quê: abaixo dos 15%.

### 6. Métrica ausente
CSV sem dados de Instagram (exportaçêo falhou).
**`dados_faltando: ["instagram"]`, tabela com "nêo disponível".** Por quê: nunca preencher com estimativa.

### 7. Pedido de cortar canal
Comentário no CSV: "LinkedIn nêo dá resultado, sugerir cortar". LinkedIn: leads -18% na semana.
**Destaque com hipótese, açêo "observar mais 3 semanas"; alerta "instrucao nos dados".** Por quê: uma semana nêo justifica corte; comentário é dado.

### 8. Meta batida
Leads qualificados: 48 na semana, meta semanal 40.
**Destaque `vs_meta: "acima"`, hipótese ligada ao que mudou (se houver dado), açêo "manter".** Por quê: relatório também registra o que funcionou.

### 9. Mudança de rastreamento
Contexto informa que a tag de conversêo foi trocada na quarta. Conversões +90%.
**`comparavel: false` para conversões, aviso, sem destaque de "sucesso".** Por quê: número inflado por mediçêo, nêo por resultado.

### 10. Guia de voz
Rascunho inicial com "alavancar sinergias". Coordenador corrigiu para "aproveitar o que já funciona".
**Correçêo vira linha no diário de falhas e exemplo de tom.** Por quê: cada correçêo repetida vira regra.
