# AWS_ProjetoPedidos

![Layout do Projeto](https://github.com/GustavoCronemberger/AWS_ProjetoPedidos/blob/main/layout.png)

## Arquitetura Serverless de Processamento de Pedidos na AWS

## Sobre o Projeto

Este projeto implementa uma arquitetura de microsserviços completa, serverless e orientada a eventos na AWS para a ingestão, validação e processamento de pedidos. A solução é projetada para ser escalável, resiliente e desacoplada, lidando com pedidos recebidos tanto em tempo real (via API REST) quanto em lote (via upload de arquivos no S3).

O projeto foi desenvolvido como parte dos laboratórios práticos da Semana do Desenvolvedor AWS, promovida pela Escola da Nuvem, com foco nos conceitos e serviços abordados na certificação AWS Certified Developer - Associate.

## Projeto Console AWS

O projeto foi criado no console da aws, com as imagens disponibilizadas aqui:[console_management]. Consta o sistema completo, conectando os fluxos de ingestão, validação, processamento e operações adicionais do ciclo de vida dos pedidos.

## Funcionalidades Principais

- **Ingestão de Múltiplas Fontes**:

  Recebimento de pedidos em tempo real através de um endpoint de API REST.
  Processamento de pedidos em lote a partir de arquivos JSON enviados para um bucket S3.

- **Processamento Assíncrono e Desacoplado**:

  Uso de filas Amazon SQS para desacoplar os serviços, garantir a entrega e suavizar picos de carga.

  Orquestração baseada em eventos com o Amazon EventBridge como barramento central para rotear eventos de negócio.

- **Resiliência e Tratamento de Erros**:

  Configuração de Dead-Letter Queues (DLQs) para capturar e isolar mensagens que falham no processamento, evitando perda de dados.

  Notificações de erro em tempo real via Amazon SNS para falhas na validação de arquivos.

- **Gerenciamento do Ciclo de Vida do Pedido**:

  Fluxos dedicados para operações de cancelamento e alteração de pedidos já processados.

- **Persistência Escalável**:

  Utilização do Amazon DynamoDB para armazenar o estado final dos pedidos e o histórico de processamento de arquivos.

## Serviços AWS Utilizados

- **Computação**:
  AWS Lambda

- **Integração de Aplicações**:

  Amazon API Gateway

  Amazon SQS (Standard e FIFO)

  Amazon EventBridge

  Amazon SNS

- **Armazenamento**:

  Amazon S3

  Amazon DynamoDB

- **Gerenciamento e Governança**:

  AWS IAM

  AWS CloudWatch (Logs)

## Infraestrutura como Código (IaC)

Toda a infraestrutura AWS para este projeto pode ser realizada pelo AWS CloudFormation, Terraform, ou qualquer outro de sua preferência. O repositório contém os templates nos formatos YAML e JSON, permitindo a criação, atualização e exclusão de todo o ambiente de forma automatizada e consistente.

## Como Funciona

A arquitetura é dividida em quatro fluxos principais que se integram.

1. Fluxo de Ingestão via API (Aula 1)

Um cliente envia um pedido via requisição POST para o endpoint /pedidos no Amazon API Gateway.

O API Gateway aciona a Lambda pre-validacao-lambda, que faz uma verificação inicial nos dados.

Se os dados forem válidos, a Lambda envia o pedido como uma mensagem para a fila Amazon SQS FIFO (pedidos-fifo-queue).

Uma segunda Lambda, validacao-pedidos-lambda, é acionada pela mensagem na fila SQS.

Esta Lambda realiza uma validação mais aprofundada e, se bem-sucedida, publica um evento NovoPedidoValidado no barramento do Amazon EventBridge.

2. Fluxo de Ingestão de Arquivos via S3 (Aula 2)

Um arquivo .json contendo um ou mais pedidos é enviado para o bucket Amazon S3 (datalake-arquivos).

O upload dispara uma notificação do S3 que envia um evento para uma fila Amazon SQS Standard (s3-arquivos-json-queue).

A Lambda validacao-s3-arquivos-lambda é acionada pela mensagem na fila SQS.

A Lambda processa o arquivo, registra o resultado (sucesso ou falha) em uma tabela DynamoDB (controle-arquivos-historico) e, em caso de erro, envia uma notificação para um tópico Amazon SNS.

Os pedidos válidos extraídos do arquivo são enviados, um a um, para a mesma fila SQS FIFO do fluxo de API (pedidos-fifo-queue), integrando-se ao fluxo principal para validação final e publicação no EventBridge.

3. Fluxo de Processamento Central de Pedidos (Aula 3)

O Amazon EventBridge captura o evento NovoPedidoValidado (originado tanto da API quanto do S3) através de uma regra (novo-pedido-validado-rule).

A regra direciona o evento para uma fila Amazon SQS Standard (pedidos-pendentes-queue), que atua como um buffer.

A Lambda processa-pedidos-lambda é acionada pela mensagem nesta fila.

Esta Lambda executa a lógica de negócio central e, ao final, persiste o estado do pedido como PEDIDO_PROCESSADO na tabela principal do Amazon DynamoDB (pedidos-db).

4. Fluxos Adicionais - Cancelamento e Alteração (Aula 4)

Para cancelar ou alterar um pedido, um evento (Cancelar Pedido ou Alterar Pedido) é enviado manualmente (ou por outro sistema) para o Amazon EventBridge.

Regras específicas (cancela-pedido-rule e altera-pedido-rule) capturam esses eventos e os direcionam para filas SQS dedicadas (cancela-pedido-queue e altera-pedido-queue).

Lambdas específicas (cancela-pedido-lambda e altera-pedido-lambda) são acionadas por suas respectivas filas.

Cada Lambda executa a lógica de negócio correspondente (cancelar ou alterar) e atualiza o item do pedido na tabela principal do Amazon DynamoDB.

## Reflexão e Aprendizados

A construção deste projeto foi uma jornada de aprendizado imersiva, muito além da simples configuração de serviços na nuvem. Foi a materialização de conceitos teóricos em uma aplicação funcional, resiliente e escalável, simulando desafios reais do mercado. Ao finalizar este laboratório, consolidei conhecimentos e desenvolvi competências que me capacitam a atuar em projetos de desenvolvimento que utilizam a AWS.

## O que eu aprendi na prática:

- **Design de Sistemas Orientados a Eventos**: Compreendi profundamente como o desacoplamento de serviços utilizando SQS e EventBridge não é apenas uma boa prática, mas a espinha dorsal de sistemas modernos e escaláveis. Aprendi a rotear eventos de negócio de forma inteligente, permitindo que a arquitetura evolua sem que um serviço precise conhecer os detalhes de implementação do outro.

- **Poder e Flexibilidade do Serverless**: A utilização extensiva do AWS Lambda demonstrou como é possível focar exclusivamente na lógica de negócio, deixando a AWS gerenciar toda a infraestrutura subjacente. Isso resulta em uma arquitetura de baixo custo operacional, com escalabilidade automática e um ciclo de desenvolvimento mais rápido.

- **Resiliência e Tratamento de Falhas**: A implementação de Dead-Letter Queues (DLQs) deixou de ser um conceito abstrato. Vi na prática como elas são cruciais para garantir a durabilidade dos dados, permitindo que mensagens com falha sejam isoladas para análise sem interromper o fluxo principal do sistema.

- **Infraestrutura como Código (IaC)**: Definir toda a arquitetura em um template CloudFormation reforçou a importância da automação, consistência e reprodutibilidade. Essa habilidade é essencial para ambientes de desenvolvimento ágeis e para a implementação de pipelines de CI/CD.

- **Solução de Problemas em Ambientes Distribuídos**: Depurar um sistema com múltiplos serviços interconectados é um desafio único. Tive que analisar logs no CloudWatch de diferentes Lambdas, monitorar métricas no EventBridge e inspecionar mensagens em filas SQS para identificar e corrigir problemas, uma competência fundamental para a manutenção de microsserviços na nuvem.

Estou confiante de que a experiência prática adquirida aqui me fornece uma base sólida para contribuir de forma significativa em equipes de desenvolvimento, ajudando a construir e manter aplicações robustas e eficientes com AWS.
