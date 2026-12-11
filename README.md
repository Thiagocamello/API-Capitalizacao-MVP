## 1ª API de Venda Capitalização – MVP

Este projeto simula o ciclo completo de criação e entrega da 1ª API da Capitalização, com foco em Product Discovery, definição de MVP, integração de sistemas e corretores e parceiros conseguirem ter acesso aos produtos da cia, de forma Digital e integrada a seu sistema.

## 🎯 Objetivo
Meu foco é transformar demandas dispersas de stakeholders internos e externos em um roadmap priorizado por valor e ROI, alinhando a squad na execução e defendendo junto à diretoria as entregas que trazem maior retorno real para o negócio.

## 🧭 Decisão de priorização: por que 17 endpoints na Fase 1 e 23 na Fase 2

O roadmap tem **40 endpoints mapeados**. A Fase 1 entregou **17**. A escolha não foi por esforço técnico, nem por ordem de pedido das áreas — foi pelo que fecha uma venda.

**O critério.** Um corretor só migra para o digital se conseguir fazer a venda inteira pela API. Se ele começar a jornada e travar no meio, volta para o telefone e não há taxa de adoção que se sustente. Então a Fase 1 foi desenhada como o **caminho mínimo que vai do cadastro à venda concluída**, e nada mais:

| Elo da jornada | O que a Fase 1 entrega | Por que não dava para cortar |
|---|---|---|
| **Pré-venda** | Cadastro de angariador (POST/GET/PUT), atividade da empresa, ponto de venda, parcelamento via cartão | Sem cadastro válido não há proposta. É a porta de entrada — o corretor não existe no sistema sem isso. |
| **Venda** | Boleto da proposta, pendências, detalhes do documento em PDF, confirmação de pagamento | É o momento em que a venda se concretiza. Sem boleto e sem confirmação de pagamento, não há venda digital. |
| **Pós-venda mínimo** | Extrato do título, dados de pagamento, endereço, negociação, cobrança | É o que evita o corretor voltar ao telefone no primeiro problema do cliente. Cobre o atendimento essencial. |

**O que ficou para a Fase 2, e por quê.** Três grupos, cada um com um motivo diferente:

1. **Dependência de outro sistema.** Sorteios, "Cliente da Sorte", consulta de parcelas pagas/agendadas/inadimplentes e resgate de título dependem de integração com o sistema de sorteios e resgates, que tem calendário próprio. Puxá-los para a Fase 1 acoplaria a entrega da API a um projeto de terceiro — e travaria a primeira venda por causa de um recurso que não bloqueia venda nenhuma.
2. **Frequência baixa no início.** Condições gerais, parâmetro de negociação, detalhe do título e documento são consultas de uso esporádico. Podem esperar sem custo de adoção.
3. **Exigem regra de negócio que ainda não estava validada.** Indexar proposta, cancelar proposta e alterar cartão de crédito mexem em estado financeiro do título. Colocá-los no MVP junto com o fluxo principal misturaria dois riscos: o de a integração não funcionar e o de a regra estar errada. Separar permitiu homologar o caminho feliz com 20+ massas antes de abrir as exceções.

**O que essa decisão custou, e eu sabia disso.** A Fase 1 é menos impressionante em número de endpoints. Em troca, garantiu o que importava: o corretor que entrou no digital conseguiu terminar a venda. É esse o número que aparece em `resultados.md` — **80% de fidelização** da carteira migrada. Uma API com 40 endpoints e nenhuma venda concluída não fideliza ninguém.

**Como isso foi defendido.** A priorização foi levada à diretoria como escolha explícita, não como corte por falta de prazo: "entregamos o ciclo que fecha a venda, e o resto vai em ondas após a primeira integração estar homologada". Escopo reduzido ao MVP, comunicado com o critério na mão — e não como promessa quebrada.

## 🚀 Resultados Alcançados
- Fidelização de 80% dos corretores da carteira migrada
- Integração de mais de 30 operações de pré-venda, venda e pós-venda
- Ciclo completo: Discovery → MVP → Expansão
- Processo homologado com mais de 20 massas de dados em JSON

## 🔍 Estrutura do Projeto
- `api_contract.json`: Exemplo da massa de teste dos corretores integrados
- `roadmap.md`: Etapas da entrega da API (Fase 1 e 2)
- `user_stories.md`: Histórias de usuário priorizadas
- `mvp_definition.md`: Critérios e escopo do MVP
- `squad_structure.md`: Estrutura da equipe do projeto
- `resultados.md`: Impacto real do projeto

## 👤 Product Owner
Thiago Camello  
[LinkedIn](https://www.linkedin.com/in/thiagocamello)
