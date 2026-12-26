# PRD — Lalouise Consultoria Sanitária

**Versão: 2.0**

[Requisitos](./requisitos.md) · [Modelo de domínio](./entidades.md) · [Glossário](../GLOSSARY.md)

## Visão do produto

O Lalouise ajuda restaurantes orientais a etiquetar alimentos, controlar vencimentos e
rastrear a manipulação e a movimentação dos alimentos etiquetados, reduzindo o esforço
operacional e mantendo um histórico para consulta em visitas sanitárias.

## Contexto e problema

A Lalouise é uma consultoria sanitária especialista em restaurantes orientais. Seu maior
desafio é manter a conformidade na manipulação dos alimentos dos clientes, que trabalham
com alimentos crus e pré-cozidos e exigem maior cuidado na verificação da qualidade.

Para garantir a manipulação correta, a consultoria implementou um fluxo de etiquetagem
no recebimento e na movimentação do alimento para setores internos. Depois da
etiquetagem, supervisores e gerentes validam etiquetas e vencimentos em rondas por turno.

### Cenário atual

- A etiquetagem manual exige alto esforço para calcular a validade, reduz o tempo de
  preparação dos alimentos e resulta em etiquetas inconsistentes.
- Etiquetas expostas a ambientes úmidos são perdidas ou rasuradas, causando descarte e
  lacunas no histórico de manipulação e no rastreio das movimentações.
- A revisão manual desloca o supervisor da coordenação da equipe que prepara os alimentos.

### Cenário ideal

- A etiquetagem e o cálculo de validade são automáticos, com emissão rápida e menos
  retrabalho, para que a equipe se concentre na preparação dos alimentos.
- O histórico permanece armazenado mesmo quando a etiqueta física é perdida, permitindo
  que a vigilância o consulte durante visitas sanitárias.
- A revisão dos vencimentos é automática e informa os supervisores sobre os vencimentos
  futuros, para que se concentrem na coordenação da equipe do setor.

## Objetivos

- Automatizar o cálculo de validade na etiquetagem dos alimentos;
- Garantir o histórico de manipulação e movimentação dos alimentos etiquetados;
- Automatizar o controle de vencimento dos alimentos etiquetados.

## Público-alvo

| Perfil | Necessidade |
| --- | --- |
| Consultor | Manter os catálogos, os restaurantes e as contas, e acompanhar o desempenho em todos os restaurantes. |
| Supervisor | Acompanhar os vencimentos do seu restaurante e coordenar a equipe sem revisão manual. |
| Colaborador | Etiquetar e movimentar alimentos com pouco esforço. |

A vigilância sanitária consulta o histórico, mas não é usuária do sistema.

## Escopo

O produto cobre os casos de uso abaixo. Capacidades não listadas estão fora do escopo
até que este documento seja atualizado.

## Casos de uso

Cada caso de uso é detalhado por requisitos funcionais, regras de negócio e requisitos
não funcionais em [requisitos.md](./requisitos.md).

| ID | Caso de uso | Resultado esperado |
| --- | --- | --- |
| UC-01 | Gerenciar acesso | Usuários entram e saem do sistema, recuperam a senha e mantêm o próprio perfil. |
| UC-02 | Gerenciar usuários | Consultores e supervisores mantêm as contas de acordo com a sua atuação. |
| UC-03 | Gerenciar restaurantes | A consultoria mantém os restaurantes atendidos. |
| UC-04 | Gerenciar armazenamentos | Os tipos de armazenamento são mantidos e vinculados a cada restaurante. |
| UC-05 | Gerenciar catálogo de alimentos | Produtos, categorias e prazos de validade são mantidos de forma única para todos os restaurantes. |
| UC-06 | Gerenciar etiquetas | Os colaboradores emitem, reimprimem e movimentam etiquetas com o vencimento calculado. |
| UC-07 | Rastrear alimentos | O histórico de manipulação, emissão, reimpressão e movimentação fica disponível para consulta. |
| UC-08 | Acompanhar vencimentos | Os supervisores são avisados dos vencimentos e confirmam consumo ou descarte. |
| UC-09 | Monitorar indicadores | A consultoria acompanha emissões, vencimentos próximos e vencidos por período e restaurante. |

## Indicadores de sucesso

- Redução do tempo e do retrabalho para etiquetar os alimentos;
- Redução das lacunas no histórico de manipulação e movimentação;
- Redução do tempo de revisão manual dos supervisores.

As metas de cada indicador serão definidas com o responsável pelo projeto.
