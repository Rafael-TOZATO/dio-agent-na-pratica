# Evidência textual — Praticar: desafio de soma de 1 até N

**Origem:** resposta do DIO Agent no Google Antigravity, compartilhada pelo participante nesta conversa.

## Síntese da orientação recebida

O agente identificou que a leitura da entrada, a inicialização do acumulador, a estrutura do laço e a saída estavam adequadas. O erro estava na atribuição `soma = i`, que substitui o valor anterior pelo valor atual da iteração.

A explicação diferenciou:
- **Substituição:** guardar somente o novo valor, descartando o anterior.
- **Acumulação:** utilizar o total anterior e adicionar a parcela da iteração atual.

Para `N = 4`, a resposta comparou o comportamento incorreto, que termina em 4, com a evolução esperada do acumulador: 0, 1, 3, 6 e 10.

O agente indicou duas formas conceituais de corrigir a linha: uma expressão explícita que soma o valor atual de `soma` com `i`, ou o operador abreviado de atribuição composta de adição. Não forneceu o programa completo e encerrou solicitando que o estudante reescrevesse a linha, preservando a proposta pedagógica do desafio.

## Conclusão registrada

O problema decorre da diferença entre atribuição simples e acumulação. A variável acumuladora deve preservar o resultado anterior e incorporar o valor da iteração corrente.

**Captura de tela:** ainda pendente. Esta transcrição foi preparada a partir da resposta textual compartilhada pelo participante e não substitui a imagem original solicitada no desafio.
