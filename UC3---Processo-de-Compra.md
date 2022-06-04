### Atores: 
Market

### Sumário: 
inicialização para fazer uma Compra

### Pré-Condição: 
O Pregão já deve ter sido iniciado
Inicializar uma compra

### Fluxo Principal: 
1. O Market envia uma requisição de compra 
2. O sistema faz a analise para saber se o pregão foi inicializado
3. O sistema inicializa e processa o pedido
4. O sistema retorna uma resposta e assim fazendo a aprovação

### Fluxo alternativo: 
1. O sistema retorna um erro caso não seja aprovado.


### Fluxo de Exceção: 
Falha ao processar o sistema