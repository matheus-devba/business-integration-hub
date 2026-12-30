# Business Integration Hub (BIH)

## Visão geral do produto

Uma plataforma de integração e sincronização de sistemas empresariais.

O Business Integration Hub (BIH) será responsável por receber informações de diferentes sistemas, processá-las, aplicar regras de integração e encaminhá-las aos sistemas de destino.

Para o projeto, vamos utilizar como referência uma empresa fictícia chamada **ConnectPro**, especializada em prestação de serviços de consultoria empresarial.

A ConnectPro utiliza diferentes softwares para gerenciar suas operações, cada um responsável por uma área específica:

- **Sistema de Atendimento:** registra solicitações, contatos e interações com clientes.
- **Sistema Comercial:** gerencia oportunidades de negócio, propostas e vendas.
- **Sistema Financeiro:** controla registros financeiros, cobranças e pagamentos.

Cada sistema possui sua própria API e interface, simulando softwares empresariais independentes. A comunicação entre eles será realizada por meio do Business Integration Hub.

## O problema empresarial

Atualmente, os sistemas trabalham de maneira independente, dificultando a comunicação e o compartilhamento de informações entre os setores.

Isso provoca situações como:

- Uma solicitação é registrada no sistema de atendimento, mas precisa ser cadastrada novamente no sistema comercial.
- Quando uma oportunidade é convertida em venda, as informações precisam ser transferidas manualmente para o financeiro.
- Dados de clientes podem ficar inconsistentes entre os diferentes sistemas.
- A equipe precisa realizar atividades manuais para manter as informações sincronizadas.
- Quando uma integração falha, não existe um mecanismo centralizado para identificar e corrigir o problema.

**Problema central: ausência de uma camada centralizada de comunicação, processamento e monitoramento entre os sistemas empresariais.**

## Solução proposta

O Business Integration Hub será essa camada intermediária.

Em vez de permitir que cada sistema precise conhecer e se comunicar diretamente com os outros, eles utilizarão o Hub como intermediário para realizar integrações.

O funcionamento será:

1. Um sistema realiza uma operação e envia os dados ao Hub.
2. O Hub recebe e valida as informações necessárias à integração.
3. Aplica as regras de negócio e transformação de dados.
4. Identifica quais sistemas precisam receber as informações.
5. Encaminha as requisições às APIs de destino.
6. Registra o resultado de cada operação.
7. Permite consultar e reprocessar operações que falharam.

O Hub não será apenas um intermediário de requisições HTTP. Também será responsável por centralizar o monitoramento e aumentar a confiabilidade das integrações.

## Fluxos operacionais principais

### Fluxo 01 — Integração entre Atendimento e Comercial

Um potencial cliente entra em contato com a ConnectPro e registra uma solicitação no sistema de atendimento, demonstrando interesse em contratar um serviço.

O Hub deverá:

1. Receber os dados da solicitação.
2. Validar os campos necessários.
3. Identificar se a solicitação possui potencial comercial.
4. Transformar os dados para o formato esperado pelo sistema comercial.
5. Encaminhar as informações à API Comercial.
6. Registrar o resultado da integração.

**Resultado esperado:** criação de uma oportunidade comercial a partir de um atendimento, evitando o cadastro manual das mesmas informações em dois sistemas.

### Fluxo 02 — Integração entre Comercial e Financeiro

Uma oportunidade comercial é convertida em venda após a aprovação de uma proposta pelo cliente.

O Hub deverá:

1. Receber os dados da venda.
2. Validar as informações necessárias.
3. Identificar os dados financeiros que precisam ser encaminhados.
4. Transformar as informações para o formato esperado pelo sistema financeiro.
5. Encaminhar os dados à API Financeira.
6. Registrar o resultado da integração.

**Resultado esperado:** criação de um registro financeiro a partir de uma venda aprovada, reduzindo a necessidade de transferência manual de informações.

### Fluxo 03 — Monitoramento e reprocessamento

Esse fluxo será responsável por tratar falhas de comunicação entre os sistemas.

Imagine que o sistema financeiro esteja indisponível durante a tentativa de integração de uma venda.

O Hub deverá:

- Identificar a falha na comunicação.
- Registrar a mensagem de erro.
- Armazenar o status da integração.
- Permitir que um administrador consulte a operação.
- Permitir uma nova tentativa de processamento.
- Evitar a criação de registros duplicados durante o reprocessamento.

Todos os registros serão armazenados em um histórico de integrações.

## Requisitos funcionais

| ID | Requisito | Prioridade |
| :--- | :--- | :---: |
| **RF01** | Receber solicitações de integração por API REST | Alta |
| **RF02** | Validar dados recebidos | Alta |
| **RF03** | Integrar solicitações do Atendimento com o Comercial | Alta |
| **RF04** | Integrar vendas aprovadas com o Financeiro | Alta |
| **RF05** | Transformar dados entre diferentes formatos e estruturas | Alta |
| **RF06** | Registrar histórico das integrações | Alta |
| **RF07** | Consultar status das operações | Alta |
| **RF08** | Reprocessar integrações com falha | Alta |
| **RF09** | Impedir processamento duplicado | Alta |
| **RF10** | Disponibilizar indicadores básicos de integração | Baixa |

## Requisitos não funcionais

| ID | Requisito |
| :--- | :--- |
| **RNF01** | Utilizar arquitetura organizada em camadas |
| **RNF02** | Validar e padronizar dados de entrada |
| **RNF03** | Registrar erros e eventos relevantes |
| **RNF04** | Proteger endpoints administrativos |
| **RNF05** | Garantir idempotência no processamento |
| **RNF06** | Disponibilizar documentação das APIs |
| **RNF07** | Implementar testes automatizados |
| **RNF08** | Permitir manutenção e expansão das integrações |

## Escopo do MVP

### Incluído no MVP

- API central de integração (Business Integration Hub).
- API simulada de Atendimento, com operações CRUD.
- API simulada Comercial, com operações CRUD.
- API simulada Financeira, com operações CRUD.
- Interfaces simples para interação com os três sistemas.
- Integração entre Atendimento e Comercial.
- Integração entre Comercial e Financeiro.
- Validação e transformação de dados.
- Histórico e logs de integração.
- Tratamento de falhas.
- Reprocessamento manual.
- Autenticação básica.
- Testes automatizados.

### Fora do MVP — Fase futura

- Inteligência artificial.
- Microsserviços distribuídos independentes.
- Interface administrativa complexa.
- Integrações com plataformas SaaS externas.
- Mensageria distribuída com Kafka ou RabbitMQ.
- Processamento distribuído de eventos.
- Aplicativo mobile.

## Arquitetura conceitual

| Camada | Responsabilidade |
| :--- | :--- |
| **API** | Receber requisições HTTP |
| **Schemas** | Validar e estruturar dados |
| **Services** | Executar regras de negócio |
| **Integrations** | Comunicar com os sistemas de destino |
| **Repositories** | Acessar o banco de dados |
| **Models** | Representar entidades persistidas |
| **Core** | Configurações e componentes compartilhados |

### Tecnologias previstas

- **Python:** linguagem principal.
- **FastAPI:** construção das APIs.
- **Pydantic:** validação dos dados.
- **SQLAlchemy:** comunicação com o banco.
- **PostgreSQL:** armazenamento.
- **Pytest:** testes automatizados.
- **HTML, CSS e JavaScript:** interfaces dos sistemas.
- **Docker:** ambiente de execução (implementação futura).

## Entidades principais do sistema

| Entidade | Finalidade |
| :--- | :--- |
| `Customer` | Representar clientes |
| `ServiceRequest` | Representar solicitações de atendimento |
| `Opportunity` | Representar oportunidades comerciais |
| `Proposal` | Representar propostas comerciais |
| `Sale` | Representar vendas aprovadas |
| `FinancialRecord` | Representar registros financeiros |
| `Integration` | Identificar integrações configuradas |
| `IntegrationLog` | Registrar execuções e resultados |
| `IntegrationEvent` | Armazenar eventos recebidos e processados |

## Objetivo do projeto

Demonstrar, por meio de uma aplicação funcional, como diferentes sistemas empresariais podem se comunicar através de uma camada centralizada de integração.

O projeto busca aplicar conhecimentos de desenvolvimento backend, APIs REST, integração de sistemas, transformação de dados, automação de processos, persistência de dados e tratamento de falhas.
