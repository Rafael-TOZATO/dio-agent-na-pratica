# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configurar o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e utilizar suas skills para estudar, praticar e planejar a carreira.

**Participante:** Rafael Ornelas Tozato  
**Repositório da entrega:** https://github.com/Rafael-TOZATO/dio-agent-na-pratica  
**Template de origem:** https://github.com/digitalinnovationone/dio-agent-na-pratica

---

## Minha entrega

> **Transparência sobre as evidências:** este README registra a análise dos arquivos oficiais do DIO Agent, o estudo do conceito, a orientação técnica para o exercício e um plano de aprendizagem contextualizado. As quatro interações foram realizadas no Google Antigravity e as capturas originais foram recebidas nesta conversa. As imagens foram selecionadas e preparadas, mas a integração disponível nesta sessão não oferece transferência de arquivos binários para o GitHub. Por isso, os arquivos de imagem ainda não constam no repositório.

### 1. Configure o DIO Agent

O arquivo oficial `AGENTS.md` define o DIO Agent como um mentor de tecnologia voltado aos estudantes da DIO. Ele estabelece a identidade, os princípios de comportamento, a base de conhecimento e as regras para selecionar skills especializadas.

A configuração prevista pelo projeto é:

1. Instalar ou utilizar um harness compatível com o padrão `AGENTS.md`. O roteiro recomenda o Google Antigravity.
2. Baixar o repositório oficial do DIO Agent e extrair os arquivos.
3. Abrir no harness a pasta que contém `AGENTS.md`.
4. Enviar a mensagem de apresentação indicada no desafio:

```text
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

**Resultado esperado:** o harness deve carregar as instruções e o agente deve se identificar como DIO Agent, explicando como pode apoiar os estudos.

**Análise documental realizada:** o `AGENTS.md` informa que o agente é um mentor de tecnologia, que deve ensinar por etapas, adaptar as explicações ao nível do estudante, utilizar skills quando pertinentes e preservar a integridade dos desafios.

**Execução confirmada:** o estudante executou a primeira interação no Google Antigravity. O agente se apresentou como DIO Agent, explicou sua identidade, as seis skills e os limites de atuação. O registro textual da resposta está em [`evidencias/configure.md`](evidencias/configure.md).

**Captura de tela selecionada:** arquivo preparado para inclusão no repositório; a transferência binária permanece pendente.

### 2. Estudar — O que é uma skill de um agente de IA?

Uma **skill** é um guia estruturado de instruções que orienta um agente a executar uma tarefa específica por meio de um processo definido. Ela reduz a improvisação e torna a atuação do agente mais consistente e reutilizável.

Uma analogia com a Gestão da Qualidade é um procedimento operacional: o procedimento descreve etapas, critérios e cuidados para executar uma atividade; a skill exerce função semelhante dentro do contexto de um agente de IA.

#### Diferença entre os componentes

| Componente | Função |
|---|---|
| Modelo de IA | Interpreta informações e gera respostas. |
| Agente | Utiliza o modelo, o contexto e as ferramentas disponíveis para perseguir um objetivo. |
| Skill | Orienta como executar uma tarefa especializada. |
| Harness | Ambiente que carrega as instruções e disponibiliza recursos ao agente. |
| Contexto | Informações necessárias para compreender a solicitação e agir adequadamente. |

No DIO Agent, as skills ficam organizadas em diretórios próprios e são descritas em arquivos `SKILL.md`. O `AGENTS.md` registra quais skills existem e em quais situações devem ser utilizadas. O estudante conversa naturalmente; o agente identifica a necessidade e aplica a orientação correspondente.

**Exemplo aplicado à Qualidade:** uma skill para apoiar a análise de não conformidades pode orientar a organização das evidências, a descrição do problema, a investigação de causas e a estruturação de ações corretivas. A aprovação de decisões críticas continua sob responsabilidade humana.

**Conclusão do estudo:** a skill transforma uma capacidade geral de IA em um procedimento especializado, documentado e reutilizável.

**Execução confirmada:** o estudante executou a solicitação de estudo no Google Antigravity e compartilhou a resposta do DIO Agent. A explicação abordou definição de skill, carregamento sob demanda, analogia com POP, exemplo de RNC, distinção entre modelo/agente/harness/skill e limites de confiabilidade. A transcrição está em [`evidencias/estudar.md`](evidencias/estudar.md).

**Captura de tela selecionada:** arquivo preparado para inclusão no repositório; a transferência binária permanece pendente.

### 3. Praticar — Desafio de lógica em JavaScript

O exercício pede a soma de todos os números inteiros de 1 até `N`. O código inicializa `soma` com zero e percorre os valores, mas utiliza a atribuição `soma = i` dentro do laço.

Esse comando substitui o conteúdo anterior da variável pelo valor atual de `i`. Por isso, ao final, a variável conserva somente o último número percorrido, em vez de manter a soma acumulada.

#### Diagnóstico com N = 4

| Momento | Valor de `i` | Conteúdo de `soma` no código original |
|---|---:|---:|
| Inicialização | — | 0 |
| Primeira iteração | 1 | 1 |
| Segunda iteração | 2 | 2 |
| Terceira iteração | 3 | 3 |
| Quarta iteração | 4 | 4 |

#### Dica para destravar

A variável acumuladora precisa preservar o resultado anterior e adicionar o valor da iteração atual. Em JavaScript, existe um operador de atribuição que combina adição e atualização da própria variável: `+=`.

Antes de alterar o código, acompanhe manualmente a evolução esperada para `N = 4`: o acumulador deve passar por **0, 1, 3, 6 e 10**.

**Aprendizado:** atribuição simples substitui o valor; acumulação considera o valor armazenado anteriormente e acrescenta a nova parcela. A orientação mantém o objetivo pedagógico do desafio: compreender o erro e realizar a correção de forma autônoma.

**Execução confirmada:** o estudante executou o desafio no Google Antigravity e compartilhou a orientação gradual do DIO Agent. A resposta identificou a atribuição que sobrescreve o acumulador, comparou substituição e acumulação e demonstrou a evolução da variável para `N = 4`, sem entregar o código completo. A transcrição está em [`evidencias/praticar.md`](evidencias/praticar.md).

**Captura de tela selecionada:** arquivo preparado para inclusão no repositório; a transferência binária permanece pendente.

### 4. Planejar — Próximo passo na Carreira AI Builder

**Objetivo profissional:** aplicar agentes de IA à automação e à governança de processos de Qualidade, mantendo rastreabilidade, critérios de validação e supervisão humana.

**Perfil considerado:** experiência profissional em Controle de Qualidade e P&D, interesse em Garantia da Qualidade, QA e Governança 4.0, formação em Engenharia Química em andamento e estudos complementares em Python para Inteligência Artificial.

**Caminho a avaliar na Carreira AI Builder:** Formação Avançada em Orquestração de Agentes de IA, desde que a Formação de base Inteligência Artificial na Prática já esteja concluída e que os fundamentos de programação, especialmente Python básico, estejam consolidados. A documentação da skill AI Builder da DIO estabelece a formação de base como etapa anterior aos caminhos de especialização.

**Projeto aplicado proposto:** protótipo de um fluxo de agentes para apoiar o tratamento de não conformidades.

#### Plano de quatro semanas

Disponibilidade proposta: uma hora por dia, de segunda a sexta-feira. O cronograma abaixo é uma organização de estudo sugerida, não uma reprodução de módulos ou carga horária oficial da formação.

| Semana | Foco de aprendizagem | Atividade prática | Marco de progresso |
|---|---|---|---|
| 1 | Fundamentos de agentes, ferramentas e supervisão humana | Mapear um processo de Qualidade e identificar entradas, saídas, riscos e pontos de aprovação. | Escopo e limites do processo documentados. |
| 2 | Planejamento, contexto e execução de tarefas por agentes | Especificar etapas, critérios de aceitação, exceções e registros necessários. | Fluxo e requisitos documentados. |
| 3 | Especialização e colaboração entre agentes | Separar responsabilidades, definir transferências de contexto e pontos de controle. | Arquitetura conceitual dos agentes documentada. |
| 4 | Integração, validação e entrega | Descrever cenários de teste, avaliar resultados e preparar documentação do protótipo. | Dossiê técnico e critérios de validação definidos. |

#### Fluxo conceitual do projeto

1. Receber o registro da não conformidade e os dados fornecidos.
2. Organizar as evidências e verificar se as informações necessárias estão presentes.
3. Apoiar a classificação do problema e a investigação de possíveis causas.
4. Estruturar propostas de ações corretivas para avaliação.
5. Encaminhar decisões críticas para aprovação humana.
6. Registrar decisões, evidências, pendências e resultado da verificação de eficácia.

**Limite de governança:** o agente não deve aprovar autonomamente a disposição de produto, a causa raiz ou a eficácia de uma ação corretiva. Essas decisões permanecem com as pessoas formalmente responsáveis pelo processo.

**Marcos:** ao final de cada semana, revisar o artefato produzido e registrar dúvidas e pendências. A ferramenta Meta de Estudo da DIO pode apoiar o acompanhamento da constância.

**Execução confirmada:** o estudante executou a solicitação de planejamento no Google Antigravity e compartilhou a resposta do DIO Agent. O plano foi ancorado nas formações públicas identificadas, separou carga horária pessoal de carga certificada, registrou pontos a validar na plataforma e estruturou quatro semanas com atividades, entregáveis e critérios de acompanhamento. A transcrição está em [`evidencias/planejar.md`](evidencias/planejar.md).

**Captura de tela selecionada:** arquivo preparado para inclusão no repositório; a transferência binária permanece pendente.

### Bônus — Próximo passo na Carreira AI Builder

O caminho de especialização em orquestração de agentes é coerente com o objetivo de automatizar processos de Qualidade. A recomendação deve respeitar a sequência indicada pela DIO: concluir primeiro a Formação Inteligência Artificial na Prática e, em seguida, avaliar a Formação Avançada em Orquestração de Agentes de IA, considerando o domínio de Python básico.

**Entrega de portfólio pretendida:** documentação de um protótipo de apoio ao tratamento de não conformidades, com responsabilidades dos agentes, critérios de validação, trilha de auditoria e aprovação humana.

### Como foi para você

O estudo da documentação permitiu compreender como o DIO Agent separa sua identidade, as instruções gerais e as skills especializadas. O exercício de lógica evidenciou a diferença entre substituir um valor e acumular resultados. O planejamento conectou o uso de agentes a um processo concreto de Qualidade, com limites de atuação e supervisão humana.

**Registro honesto da experiência:** este texto consolida a análise e a preparação técnica do desafio. A experiência de primeira utilização do agente só poderá ser registrada como concluída depois da interação efetiva no harness e da inclusão das respectivas capturas.

---

## Checklist de entrega

- [x] Repositório criado a partir do template oficial.
- [x] Instruções e documentação fornecidas do DIO Agent analisadas.
- [x] Conceito de skill estudado e documentado.
- [x] Desafio JavaScript diagnosticado com orientação sem solução pronta.
- [x] Plano de aprendizagem e aplicação profissional estruturados.
- [x] Executar a apresentação do agente no harness; transcrição registrada em `evidencias/configure.md`.
- [ ] Publicar a captura da apresentação em `evidencias/configure.jpg`.
- [x] Executar a explicação da skill no harness; transcrição registrada em `evidencias/estudar.md`.
- [ ] Publicar a captura da explicação em `evidencias/estudar.jpg`.
- [x] Executar a orientação do desafio no harness; transcrição registrada em `evidencias/praticar.md`.
- [ ] Publicar a captura da orientação em `evidencias/praticar.jpg`.
- [x] Executar o planejamento no harness; transcrição registrada em `evidencias/planejar.md`.
- [ ] Publicar a captura do planejamento em `evidencias/planejar.jpg`.
- [ ] Inserir os quatro arquivos JPEG selecionados em `evidencias/`.
- [ ] Submeter o link do repositório na plataforma DIO.

## Referências oficiais

- [Template do desafio DIO Agent na Prática](https://github.com/digitalinnovationone/dio-agent-na-pratica)
- [Repositório oficial do DIO Agent](https://github.com/digitalinnovationone/dio-agent)
- [Google Antigravity — documentação](https://antigravity.google/docs)
- [DIO](https://www.dio.me)
