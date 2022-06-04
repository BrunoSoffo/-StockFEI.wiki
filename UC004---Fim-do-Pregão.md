### Atores: 
Market


### Sumário: 
O sistema faz o encerramento do Pregão


### Pré-Condição: 
O Pregão já deve ter sido iniciado
O sistema verifica se o pregão está ativo e faz a checagem de horário


### Fluxo Principal: 
1. O Market envia uma requisição de fechamento de pregão 
2. É feito a validação do horário pelo sistema
3. É retornado um erro do sistema, um informativo de que as compras e vendas foram encerradas
4. O sistema é fechado


### Fluxo alternativo: 
1. horário entre 10:00 - 16:59


### Fluxo de Exceção: 
Falha ao processar o sistema por falta de conexão