# CRM — Captura de Leads via Webhook

Projeto de automação desenvolvido para o cenário fictício da Academia Performance, com o objetivo de integrar a captura de leads ao CRM HubSpot por meio de uma API HTTP.

## Objetivo

Automatizar o cadastro e a atualização de contatos, reduzir tarefas manuais e impedir que solicitações sem autenticação ou sem campos obrigatórios cheguem ao CRM.

## Tecnologias

- n8n — orquestração da automação
- HubSpot CRM — gerenciamento de contatos
- HTTP, JSON e Webhooks — integração entre sistemas
- Header Auth e OAuth 2.0 — autenticação
- PowerShell — testes de integração

## Arquitetura

```mermaid
flowchart TD
    A[Webhook POST] --> B[Edit Fields]
    B --> C{Campos obrigatórios presentes?}
    C -->|Sim| D[HubSpot: criar ou atualizar contato]
    D --> E[HTTP 200]
    C -->|Não| F[HTTP 400]
```

## Instalação

1. Importe `crm-captura-de-leads.json` no n8n.
2. Configure uma credencial Header Auth com o cabeçalho `x-api-key` e uma chave secreta própria.
3. Configure a credencial OAuth 2.0 do HubSpot.
4. Crie ou confirme a propriedade personalizada de contato `plan_of_interest` no HubSpot e ajuste os valores aceitos conforme necessário.
5. Teste o workflow antes de publicá-lo. Após a publicação, utilize a URL de produção do seu Webhook.

## Exemplo de requisição

Método: `POST` · Caminho: `/webhook/academia-performance-leads`

```bash
curl -X POST 'https://SEU-N8N/webhook/academia-performance-leads' \
  -H 'Content-Type: application/json' \
  -H "x-api-key: $API_KEY" \
  -d '{"nome":"Cliente Exemplo","email":"cliente@example.com","telefone":"51999999999","plano":"Anual","mensagem":"Interesse em conhecer a academia"}'
```

Defina a variável `API_KEY` de forma segura antes do teste. Não inclua chaves no código-fonte.

| Campo | Obrigatório |
|---|---|
| nome | Sim |
| email | Sim |
| telefone | Sim |
| plano | Não |
| mensagem | Não |

## Respostas

**HTTP 200 — Sucesso**

```json
{"success":true,"message":"Lead cadastrado ou atualizado com sucesso."}
```

**HTTP 400 — Dados obrigatórios ausentes**

```json
{"success":false,"message":"Dados obrigatorios ausentes.","required_fields":["nome","email","telefone"]}
```

Requisições sem autenticação válida são rejeitadas pelo Webhook.

## Testes realizados

| Cenário | Resultado observado |
|---|---|
| Requisição sem chave | Bloqueada |
| Dados completos em ambiente de teste | Resposta de sucesso |
| Telefone ausente em ambiente de teste | Resposta de erro |
| Dados completos na URL de produção | HTTP 200 e contato visível no HubSpot |
| Dados obrigatórios ausentes na URL de produção | HTTP 400 |

## Segurança e limitações

O workflow utiliza autenticação por cabeçalho e credenciais OAuth 2.0. A versão destinada ao portfólio não deve conter segredos ou dados reais de clientes.

A validação atual verifica a presença de nome, e-mail e telefone, mas não garante a validade de seus formatos. Tratamento personalizado de falhas do CRM, limitação de requisições e testes de duplicidade são melhorias futuras. Os testes acima referem-se ao workflow original; a importação da versão sanitizada ainda precisa ser validada.

## Autor

Gabriel — projeto de portfólio em automação de processos e integração de sistemas.
