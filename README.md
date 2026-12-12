## 1ª API de Venda Capitalização – MVP

Este projeto simula o ciclo completo de criação e entrega da 1ª API da Capitalização, com foco em Product Discovery, definição de MVP, integração de sistemas e corretores e parceiros conseguirem ter acesso aos produtos da cia, de forma Digital e integrada a seu sistema.

## 🎯 Objetivo
Meu foco é transformar demandas dispersas de stakeholders internos e externos em um roadmap priorizado por valor e ROI, alinhando a squad na execução e defendendo junto à diretoria as entregas que trazem maior retorno real para o negócio.

## 🧭 Escopo e contagem: o que foi entregue nesta API

**A régua, declarada uma vez:** uma *operação* é uma funcionalidade de negócio (ex.: Angariador); um *endpoint* é um método HTTP (POST, GET, PUT). Angariador é 1 operação e 3 endpoints. É por isso que os números abaixo diferem dos que aparecem em listas de endpoints.

| Etapa | Operações | Endpoints | Origem |
|---|---|---|---|
| **Pré-venda** | 4 | 7 | Entregues nesta API |
| **Venda** | 5 | 6 | Entregues nesta API |
| **Pós-venda** | 7 | 6 | **Já existentes** no site de atendimento do cliente, reaproveitados pela API |
| **Total disponível na API de venda** | 16 | 19 | 13 endpoints construídos + 6 reaproveitados |

**A distinção importa.** A pós-venda não faz parte da minha entrega: extrato, títulos, dados de pagamento, endereço, negociação e cobrança já existiam como autoatendimento no site de consulta do cliente. A API de venda apenas expõe as mesmas consultas ao parceiro. O que eu construí foram os **13 endpoints de pré-venda e venda** — o caminho que leva do cadastro do corretor à proposta emitida.

**Por que a pré-venda está dentro da venda.** Porque sem ela não existe venda. O corretor só emite proposta se antes estiver cadastrado como angariador, vinculado a um ponto de venda ativo, com a atividade da empresa válida. São etapas de um mesmo fluxo: a linha de montagem começa no cadastro e termina na proposta emitida.

## 🧭 Decisão de priorização

O roadmap tem **36 endpoints mapeados** (19 na Fase 1, 17 na Fase 2). A escolha do que entrou primeiro não foi por esforço técnico, nem por ordem de pedido das áreas — foi pelo que fecha uma venda.

**O critério.** Um corretor só migra para o digital se conseguir fazer a venda inteira pela API. Se ele começar a jornada e travar no meio, volta para o telefone e não há taxa de adoção que se sustente. Então a Fase 1 foi desenhada como o **caminho mínimo que vai do cadastro à venda concluída**, e nada mais.

**O que ficou para a Fase 2.** Sorteios e resgate dependem de integração com um sistema de terceiro, com calendário próprio — puxá-los para a Fase 1 travaria a primeira venda por um recurso que não bloqueia venda nenhuma. Consultas de uso esporádico (condições gerais, parâmetro de negociação, detalhe do título, documento) podiam esperar sem custo de adoção. E as operações que mexem em estado financeiro do título (indexar proposta, cancelar proposta, alterar cartão) foram separadas para não misturar dois riscos: o de a integração falhar e o de a regra estar errada. A homologação do caminho principal veio antes das exceções.

**O que a decisão custou.** A Fase 1 é menos impressionante em número de endpoints. Em troca, garantiu o que importava: o corretor que entrou no digital conseguiu terminar a venda. É esse o número que aparece em `resultados.md` — **80% de fidelização** da carteira migrada. Uma API com todos os endpoints e nenhuma venda concluída não fideliza ninguém.

## 🚀 Resultados Alcançados
- Fidelização de 80% dos corretores da carteira migrada
- 13 endpoints construídos de pré-venda e venda (9 operações), sobre 6 endpoints de pós-venda já existentes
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
