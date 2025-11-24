# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-reverse-hub.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-reverse-hub.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-reverse-hub.state.mcp.create` - Criação de novo MCP
- `mcp-reverse-hub.state.mcp.update` - Atualização de MCP existente
- `mcp-reverse-hub.state.mcp.delete` - Exclusão de MCP
- `mcp-reverse-hub.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-reverse-hub.state.events.>` - Todos os eventos de estado
- `mcp-reverse-hub.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-reverse-hub.state.events.template` - Eventos relacionados a templates
- `mcp-reverse-hub.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-reverse-hub.state.cache.invalidate` - Invalidação de cache
- `mcp-reverse-hub.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-reverse-hub.mcp.generate` - Geração de projeto MCP
- `mcp-reverse-hub.mcp.validate` - Validação de projeto MCP
- `mcp-reverse-hub.mcp.deploy` - Deploy de projeto MCP
- `mcp-reverse-hub.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-reverse-hub.mcp.handlers.>` - Todos os handlers MCP
- `mcp-reverse-hub.mcp.handlers.tools` - Handlers de tools
- `mcp-reverse-hub.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-reverse-hub.ai.chat` - Requisições de chat
- `mcp-reverse-hub.ai.rag` - Operações de RAG
- `mcp-reverse-hub.ai.memory` - Operações de memória
- `mcp-reverse-hub.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-reverse-hub.ai.models.>` - Operações com modelos
- `mcp-reverse-hub.ai.models.load` - Carregamento de modelo
- `mcp-reverse-hub.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-reverse-hub.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-reverse-hub.infrastructure.storage.>` - Operações de storage
- `mcp-reverse-hub.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-reverse-hub.services.orchestration.>` - Operações de orquestração
- `mcp-reverse-hub.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-reverse-hub.monitoring.metrics.>` - Publicação de métricas
- `mcp-reverse-hub.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-reverse-hub.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-reverse-hub.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-reverse-hub.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-reverse-hub.<componente>.<evento>` ou `mcp-reverse-hub.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-reverse-hub-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-reverse-hub.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-reverse-hub.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-reverse-hub.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-reverse-hub.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

