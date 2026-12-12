# Resultados do Projeto

## Números

| Indicador | Resultado | Como foi medido |
|---|---|---|
| **Fidelização dos corretores migrados** | **80%** da carteira migrada da SulAmérica permaneceu integrada | Corretores que mantiveram operação via API após a migração, comparados ao total migrado |
| **Escopo da API** | **13 endpoints construídos** de pré-venda e venda, sobre **6 endpoints de pós-venda** que já existiam no site de atendimento | Roadmap em `roadmap.md`, com a régua de contagem e a origem de cada etapa |
| **Confiabilidade da integração** | **20+ massas de dados** homologadas | Cenários de sucesso e de erro em JSON, por endpoint e por método |

## O que os números significam

**80% de fidelização é o número principal, e precisa de contexto.** A carteira da SulAmérica foi migrada para uma estrutura nova, com uma API que ainda não existia. O risco era o corretor não conseguir operar e migrar a venda de volta para o telefone. Os 80% indicam que **quatro em cada cinco corretores seguiram vendendo pelo canal digital** — o resto voltou ao atendimento assistido, não se perdeu.

**13 endpoints construídos não é entrega parcial — é escopo escolhido.** A entrega foi a pré-venda e a venda: o ciclo que vai do cadastro do corretor à proposta emitida. A pós-venda aparece no roadmap porque a API também a expõe, mas ela **já existia** como autoatendimento no site de consulta do cliente e não foi construída aqui. O critério está no README, na seção "Escopo e contagem".

## O que o projeto deixou de aprendizado

1. **Escopo do MVP é decisão de produto, não sobra de prazo.** Se o MVP for comunicado como "não deu tempo de fazer tudo", a percepção é de falha. Comunicado como "entregamos o ciclo que fecha a venda", é escolha. A diferença está no critério escrito, não no número de endpoints.
2. **Homologar com massa real e cedo economiza mais que testar no fim.** Os erros de campo e de tipo apareceram nas primeiras 20 massas; se tivessem aparecido em produção, seriam incidentes e não bugs.
3. **O que fideliza é o corretor conseguir terminar a venda.** Métrica de adoção no meio do funil engana; a única que importa é "conseguiu concluir".
4. **Reaproveitar o que existe vale mais que reconstruir.** A pós-venda já estava pronta no site de atendimento; expô-la ao parceiro custou uma fração do que custaria refazê-la, e o corretor ganhou a carteira inteira no mesmo canal.
