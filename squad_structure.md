# Squad do Projeto – API Venda Capitalização

## Formato de trabalho
Squad multidisciplinar em Scrum, com sprints de duas semanas e homologação ao fim de cada ciclo. Product Owner e time de engenharia no mesmo fórum de decisão: nenhuma regra de negócio entrava em desenvolvimento sem antes estar escrita e acordada com a área de produto.

## Papéis

| Papel | Responsabilidade no projeto |
|---|---|
| **Product Owner** | Thiago Camello — dono do roadmap e do backlog. Priorização por valor e ROI, definição do escopo do MVP, escrita e aceite das histórias, regras de negócio da Capitalização, homologação funcional dos endpoints e ponte com as áreas de negócio e com a diretoria. |
| **Agilista / Scrum Master** | Facilitação das cerimônias, remoção de impedimentos, acompanhamento de burndown e proteção do foco do time durante a sprint. |
| **Arquiteto de Soluções** | Desenho da integração, definição do contrato da API (payloads em JSON, métodos HTTP, padrão de erros), decisões de segurança e de performance. |
| **Desenvolvedores** | Construção dos endpoints, testes unitários e integração com o sistema de retaguarda. |
| **Analista de TI** | Apoio na integração com a retaguarda, levantamento de campos e de restrições do sistema legado. |

## Como as decisões eram tomadas
O Product Owner definia **o que** e **por quê**; a arquitetura definia **como**. Quando a regra de negócio e a restrição técnica divergiam, a decisão subia para uma conversa de trinta minutos com os dois lados — nunca para uma troca de e-mails de três dias.

## Ritual de homologação
Cada endpoint só era aceito depois de testado com massa real em JSON, em todos os métodos combinados (GET, POST, PUT), com evidência registrada. Foram mais de 20 massas de dados cobrindo cenários de sucesso e de erro — o critério está detalhado em `mvp_definition.md`.
