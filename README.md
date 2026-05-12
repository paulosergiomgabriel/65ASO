# 65ASO
Trabalho final da disciplina IT Architecture Design e Styles

Este repositório contém a documentação e o blueprint arquitetural de uma plataforma de orquestração de entregas de alta performance. O foco do projeto é resolver desafios críticos de latência, consistência e escalabilidade em sistemas distribuídos.

## 🎯 Visão Geral

A solução foi projetada sob a ótica de um **Arquiteto de Soluções**, priorizando a separação de interesses e a resiliência do ecossistema. O sistema atua como o motor invisível que conecta usuários, motoristas e gateways de pagamento em milissegundos.

## 🏗️ Modelo de Arquitetura (C4 Model)

Utilizamos o padrão **C4 Model** para garantir clareza em diferentes níveis de abstração:

### Nível 1: Contexto
Focado no fluxo de valor. O sistema orquestra a interação entre o usuário/passageiro e o motorista, consumindo serviços externos de geolocalização (Google Maps API) e processamento financeiro.

### Nível 2: Contêineres
Adoção de estratégia **Cloud Native**:
- **Web/Mobile Apps:** Interfaces desacopladas via API Gateway.
- **API Gateway:** O orquestrador central que gerencia autenticação, rate limiting e roteamento.
- **Databases Poliglotas:** Uso de persistência otimizada para cada domínio de serviço.

### Nível 3: Componentes
Detalhamento dos módulos internos do Gateway, incluindo o motor de **Matching** e o gestor de **Idempotência** para pagamentos seguros.

## 🛠️ Stack Tecnológica

- **Comunicação:** Event-Driven Architecture (EDA) com **Apache Kafka**.
- **Cache & Geo-Store:** **Redis Geohashing** para busca de proximidade com latência < 500ms.
- **Resiliência:** Implementação de padrões de **Circuit Breaker** para evitar falhas em cascata.
- **Cloud:** Infraestrutura escalável com foco em disponibilidade de 99.9%.

## 🛡️ ASRs (Architectural Significant Requirements)

Nossas decisões técnicas são pautadas pelos seguintes requisitos:

1.  **Disponibilidade:** Alvo de 99.9% uptime através de redundância e failover.
2.  **Performance:** Matching de motoristas em tempo real (sub 5 segundos).
3.  **Escalabilidade:** Auto-scaling horizontal para suportar picos de 100k pedidos/hora.
4.  **Segurança:** Criptografia ponta-a-ponta e conformidade com PCI-DSS e LGPD.
5.  **Resiliência:** Estratégia de *Graceful Degradation* para serviços não essenciais.

## 🚦 Mitigação de Riscos Técnicos

Para evitar o cenário de inconsistência (cobrança sem serviço), a arquitetura utiliza:
- **Transações Distribuídas:** Garantindo que o status do pedido e o pagamento estejam sempre sincronizados.
- **Observabilidade:** Monitoramento ativo de latência e saúde dos microserviços.
