# Resultados do Projeto

## Números

| Indicador | Resultado | Como foi medido |
|---|---|---|
| **Fidelização dos corretores migrados** | **80%** da carteira migrada da SulAmérica permaneceu integrada | Corretores que mantiveram operação via API após a migração, comparados ao total migrado |
| **Retrabalho operacional** | **−35%** no tempo de resolução de incidentes | Padronização de checklists e documentação de ocorrências (50+ incidentes catalogados) |
| **Adoção por operação** | **40 endpoints** mapeados, **17 entregues na Fase 1** | Roadmap em `roadmap.md`, com critério de priorização no README |
| **Confiabilidade da integração** | **20+ massas de dados** homologadas | Cenários de sucesso e de erro em JSON, por endpoint e por método |

## O que os números significam

**80% de fidelização é o número principal, e precisa de contexto.** A carteira da SulAmérica foi migrada para uma estrutura nova, com uma API que ainda não existia. O risco era o corretor não conseguir operar e migrar a venda de volta para o telefone. A meta interna era manter a operação digital funcionando sem queda de produtividade. Os 80% indicam que **quatro em cada cinco corretores seguiram vendendo pelo canal digital** — o resto voltou ao atendimento assistido, não se perdeu.

**−35% no tempo de resolução** veio de padronização, não de tecnologia. Antes, cada incidente era tratado como caso único: sem checklist, sem causa raiz documentada, sem histórico. Com a catalogação de 50+ incidentes e checklists por tipo de falha, o time passou a reconhecer o padrão e resolver sem redescobrir o problema. É a melhoria mais barata do projeto e a que mais rápido apareceu.

**17 de 40 endpoints não é entrega parcial — é escopo escolhido.** A Fase 1 priorizou o ciclo que fecha a venda. O critério está documentado no README, na seção "Decisão de priorização".

## O que o projeto deixou de aprendizado

1. **Escopo do MVP é decisão de produto, não sobra de prazo.** Se o MVP for comunicado como "não deu tempo de fazer tudo", a percepção é de falha. Comunicado como "entregamos o ciclo que fecha a venda", é escolha. A diferença está no critério escrito, não no número de endpoints.
2. **Homologar com massa real e cedo economiza mais que testar no fim.** Os erros de campo e de tipo apareceram nas primeiras 20 massas; se tivessem aparecido em produção, seriam incidentes e não bugs.
3. **O que fideliza é o corretor conseguir terminar a venda.** Métrica de adoção no meio do funil engana; a única que importa é "conseguiu concluir".
4. **Documentar incidente é trabalho de produto.** Foi o que transformou 50+ casos dispersos em −35% de tempo de resolução.
