# Evidência textual — Estudar: conceito de skill

**Origem:** resposta do DIO Agent no Google Antigravity, compartilhada pelo participante nesta conversa.

## Síntese da resposta recebida

O agente definiu skill como um módulo reutilizável de instruções, normalmente documentado em `SKILL.md`, que orienta a execução de uma tarefa específica com método e critérios consistentes.

A explicação utilizou a analogia com um Procedimento Operacional Padrão da Gestão da Qualidade: a skill define quando aplicar, entradas necessárias, etapas, critérios de aceitação e limites de atuação.

Também abordou:
- **Carregamento sob demanda:** o arquivo principal `AGENTS.md` mantém um índice das skills; a skill pertinente é carregada quando a solicitação corresponde à sua descrição.
- **Arquitetura:** distinção entre modelo de IA, agente, harness e skill.
- **Aplicação em Qualidade:** exemplo de uma skill de triagem de não conformidades, com verificação de evidências, classificação, análise de causas e encaminhamento de ações para aprovação humana.
- **Aplicação em QA:** exemplo de uma skill para validar rastreabilidade de requisitos e cobertura de testes.
- **Limites:** skill não altera os pesos do modelo, não é equivalente a uma ferramenta/script e não garante execução determinística; validações automáticas e supervisão humana continuam necessárias.

## Conclusão registrada

A skill padroniza o método de trabalho do agente, enquanto ferramentas e scripts fornecem capacidades de execução. Em processos críticos, a skill deve estabelecer critérios, limites e pontos de aprovação, sem substituir controles determinísticos nem responsabilidade humana.

**Captura de tela:** ainda pendente. Esta transcrição foi preparada a partir da resposta textual compartilhada pelo participante e não substitui a imagem original solicitada no desafio.
