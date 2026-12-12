# Roadmap do Projeto – API de Venda Capitalização

## Como contar

- **Operação** = uma funcionalidade de negócio (ex.: Angariador).
- **Endpoint** = um método HTTP (POST, GET, PUT) de uma operação.
- Angariador é **1 operação e 3 endpoints**. Por isso a contagem de operações é menor que a de endpoints.

## Origem de cada etapa

| Etapa | Origem |
|---|---|
| **Pré-venda** | Construída nesta API |
| **Venda** | Construída nesta API |
| **Pós-venda** | **Já existente** no site de atendimento do cliente (autoatendimento). A API de venda apenas expõe as mesmas consultas ao parceiro — não foi construção nova. |


## Fase 1 – MVP
### PRÉ-VENDA
- POST: Angariador
- GET: Angariador
- PUT: Angariador
- GET: Atividade da Empresa
- POST: Ponto de Venda
- GET: Ponto de Venda
- GET: Parcelamento via Cartão

### VENDA
- POST: Proposta
- GET: Proposta
- GET: Boleto da Proposta
- GET: Pendencias da Proposta
- GET: Consulta Detalhes do Documento da Proposta - PDF
- GET: Pagamento Efetivado Cartão On Line

### PÓS-VENDA (já existente no site de atendimento — reaproveitada, não construída)
- GET: Dados de Pagamento
- GET: Endereço
- GET: Extrato do título
- GET: Negociação do Título
- GET: Título
- GET: Cobrança do Título

## Fase 2 – Expansão
### PRÉ-VENDA
- GET: Condições Gerais
- GET: Parâmetro da Negociação
- POST: Indexar Proposta do Cliente

### VENDA
- GET: Proposta Cancelada
- GET: Status da Proposta

### PÓS-VENDA
- GET: Documento
- GET: Detalhe Título
- GET: Cliente da Sorte
- GET: Simulador de Sorteios
- GET: Parcelas Pagas
- GET: Parcelas Agendadas
- GET: Parcelas Inadimplentes
- POST: Enviar Documentos
- POST: Resgate Título
- PUT: Cartão de Crédito
- PUT: Dados de Pagamento
- PUT: Endereço
