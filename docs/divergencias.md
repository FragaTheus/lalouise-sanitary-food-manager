# Divergências entre os documentos

Registro das divergências, lacunas e conflitos entre os documentos de `docs/`, avaliados
em 2026-12-26: [PRD](./prd.md), [requisitos](./requisitos.md), [entidades](./entidades.md),
os [ADRs](./adr/) e, como referência de termos, o [glossário](../GLOSSARY.md). Os pontos
sobre arquivos fora de `docs/`, como as instruções do Copilot, estão em [Fora de docs/](#fora-de-docs).

Este documento não decide nada: cada linha indica a decisão que o responsável pelo projeto
precisa tomar. Ao resolver um item, atualize os documentos afetados, marque-o na
[lista de pendências](#pendências-para-acompanhar) e remova a linha da tabela.

**Gravidade:** **Alta** impede ou contradiz a especificação de uma funcionalidade ou o
modelo; **Média** gera ambiguidade que será descoberta durante a especificação;
**Baixa** afeta a clareza ou a manutenção dos documentos.

## Divergências

| ID | Gravidade | Tema | Onde | Divergência ou conflito | Decisão necessária |
| --- | --- | --- | --- | --- | --- |
| DV-01 | Alta | Consumo e descarte sem modelo | requisitos RF-029, RN-020, RN-021; entidades *Notificação*; PRD UC-08 | O sistema deve registrar a confirmação de consumo ou descarte e interromper os avisos, mas nenhuma entidade guarda a confirmação. *Notificação* só tem etiqueta, mensagem e data, sem destinatário, tipo nem restaurante. | Definir como a confirmação e o tipo de notificação são representados. |
| DV-02 | Alta | Quem confirma e quem recebe o descarte | PRD UC-08; requisitos RF-029, RF-030 e questões em aberto; glossário *Notificação* | O PRD diz que os supervisores confirmam. O requisito não define o ator e a questão em aberto pergunta quem confirma. O glossário destina a notificação de descarte ao supervisor, que poderia ser notificado da própria confirmação. | Definir o ator da confirmação e o destinatário da notificação de descarte. |
| DV-03 | Alta | Operador sem perfil correspondente | PRD UC-06 e público-alvo; requisitos RF-022; glossário *Operador*; entidades *Evento de rastreabilidade* | O PRD diz que os colaboradores emitem, reimprimem e movimentam. O requisito e o glossário usam "operador", sem dizer quais perfis podem atuar. O *Responsável* do evento aceita qualquer conta, inclusive de consultor. | Definir quais perfis executam emissão, reimpressão, movimentação e manipulação. |
| DV-04 | Alta | Matriz de permissões incompleta | requisitos RF-009 a RF-011, RF-013, RF-016, RF-019 a RF-027, RF-031 a RF-033; RNF-001 | Mais da metade dos requisitos funcionais não informa o perfil autorizado. O RNF-001 exige acesso restrito por perfil e restaurante, mas não pode ser verificado sem essa matriz. | Definir, por requisito, os perfis autorizados e o alcance por restaurante. |
| DV-05 | Alta | Alcance do supervisor sobre usuários | requisitos RF-007, RF-008, RN-001, RN-002, RNF-001 | O RF-007 permite que o supervisor edite, desative e bloqueie "usuários" e altere senhas, sem limitar ao próprio restaurante nem excluir consultores. Isso conflita com o RNF-001 e com a atuação global exclusiva do consultor. | Limitar o alcance do supervisor e decidir se ele pode alterar a senha de outros usuários. |
| DV-06 | Alta | Etiqueta, impressão e lote | entidades *Etiqueta*, *Lote*; requisitos RN-010, RN-012; ADR 0002; pedido original | A decisão original era que "mais de uma impressão aponte para o mesmo lote". Os documentos fazem as cópias e as reimpressões compartilharem a mesma etiqueta, e o lote só agrupa etiquetas de movimentações. Nenhum documento diz quando um lote é criado (por exemplo, no recebimento) nem se ele tem um código legível. | Confirmar se cada impressão é uma etiqueta do mesmo lote ou se todas compartilham a etiqueta, e definir a criação e a identificação do lote. |
| DV-07 | Alta | Estado da impressão sem modelo | requisitos RN-011, RNF-004; entidades *Etiqueta*, *Evento de rastreabilidade* | A emissão só conta após a confirmação da impressão e uma nova tentativa não pode duplicar o registro. A *Etiqueta* tem data de emissão, mas não tem estado (pendente, concluída, falha) nem identificação da tentativa. | Definir o ciclo de vida da emissão antes da confirmação e como as tentativas são identificadas. |
| DV-08 | Alta | Avisos de vencimento e prazos curtos | requisitos RN-019, RN-008; entidades *Produto*, *Etiqueta* | Os avisos ocorrem três, dois e um dia antes do vencimento, mas o prazo de validade é uma duração livre. Com um prazo menor que três dias, parte dos avisos cairia antes da emissão. A granularidade (dia ou hora) também não está definida. | Definir o comportamento para prazos curtos e a regra de horário dos avisos. |
| DV-09 | Alta | Alertas após a movimentação | requisitos RF-024, RN-013, RN-019, RN-020; entidades *Notificação*, *Etiqueta* | A movimentação cria outra etiqueta no mesmo lote, e a notificação referencia a etiqueta. O mesmo alimento pode gerar avisos duplicados, e a confirmação de consumo pode se referir a uma etiqueta ou ao lote. A questão em aberto só trata do recálculo. | Definir se alertas e confirmações pertencem à etiqueta ou ao lote e o destino dos avisos da etiqueta de origem. |
| DV-10 | Alta | Autor obrigatório em registros automáticos | entidades *Entidade base*; requisitos RNF-005, RF-028 | A entidade base exige um autor autenticado, mas notificações são geradas pelo sistema e a solicitação de recuperação de senha é feita sem autenticação. A *Sessão* também é criada antes da autenticação. | Definir o autor desses registros ou tornar o campo opcional. |
| DV-11 | Alta | Movimentação para armazenamento sem prazo | requisitos RF-024, RN-007, RN-013, RN-014 | A RN-007 só restringe a emissão aos armazenamentos com prazo para o produto. A movimentação emite uma etiqueta, mas as regras não dizem se o mesmo bloqueio vale nem como calcular o vencimento no destino. | Definir se a RN-007 vale para movimentação e como o vencimento do destino é calculado. |
| DV-12 | Alta | Contagem de emissões | requisitos RN-017, RF-024, RF-032; entidades *Evento de rastreabilidade* | A movimentação emite uma etiqueta, e os indicadores contam "cada emissão uma vez". Não está claro se a emissão decorrente de movimentação entra em "etiquetas emitidas". | Definir se movimentações entram no indicador de emissões. |
| DV-13 | Média | Colaborador e supervisor | entidades *Colaborador*; requisitos RN-002, perfis; glossário; PRD | O modelo tem uma entidade *Colaborador* com função (colaborador ou supervisor). O glossário, o PRD e os requisitos tratam colaborador e supervisor como perfis distintos. "Colaborador" tem dois sentidos: a conta e a função. | Padronizar os termos para a conta e para a função. |
| DV-14 | Média | "Perfil" com dois sentidos | requisitos (tabela de perfis, RF-004); entidades (*Função*) | "Perfil" designa o papel do usuário na tabela de perfis e a página da própria conta no RF-004. O modelo usa "função". | Escolher um termo para cada conceito. |
| DV-15 | Média | Gerente sem perfil | PRD (contexto); glossário; entidades | O PRD cita "supervisores e gerentes" nas rondas atuais, mas gerente não existe nos requisitos, no glossário nem no modelo. | Confirmar se gerente é um perfil do produto, equivale a supervisor ou é apenas contexto. |
| DV-16 | Média | Estados sem transição de volta | requisitos RF-007, RF-010, RF-015; entidades *Autenticação*, *Restaurante*, *Categoria* | Usuários e restaurantes podem ficar bloqueados, mas não há requisito para desbloqueá-los. Categorias podem ser desativadas, mas não reativadas, ao contrário de produtos e tipos de armazenamento. | Definir as transições permitidas de cada situação. |
| DV-17 | Média | Efeito dos estados inativos | requisitos RN-007; entidades *Armazenamento do restaurante*, *Produto*, *Tipo de armazenamento* | Nenhuma regra diz se produtos, tipos, categorias ou restaurantes inativos ou bloqueados podem ser usados em novas emissões ou movimentações. O vínculo entre restaurante e armazenamento não tem situação e não há requisito para desvinculá-lo. | Definir os efeitos de cada situação e se vínculos podem ser desfeitos. |
| DV-18 | Média | Histórico sujeito a edição do catálogo | requisitos RF-010, RF-017, RNF-006; entidades *Etiqueta*, *Lote* | O nome e a categoria do produto e os dados do restaurante podem ser editados, mas a etiqueta e o lote guardam só referências, sem cópia dos valores da época. A edição pode alterar o histórico consultado em visitas sanitárias. | Definir se o histórico preserva os valores da época. |
| DV-19 | Média | Dados do restaurante | requisitos RF-009; entidades *Restaurante* | "Nome" e "nome fantasia" não são distinguidos, o CNPJ não tem regra de validade nem de unicidade e o tipo "Endereço" não é definido. | Definir o significado de cada nome, as regras do CNPJ e os campos do endereço. |
| DV-20 | Média | Manipulação sem gatilho | requisitos RF-026, RF-027; glossário *Manipulação*; PRD UC-07 | O sistema deve registrar eventos de manipulação, mas nenhum requisito descreve como a manipulação é registrada ou quem a registra. A definição do glossário é genérica. | Definir o que é manipulação e como é registrada. |
| DV-21 | Média | Credenciais e sessão | requisitos RF-001, RF-003; entidades *Autenticação*, *Sessão*, *Solicitação de recuperação de senha* | O e-mail não tem regra de unicidade nem se é o identificador de acesso. O envio do link de recuperação depende de um canal de e-mail que nenhum requisito menciona. A duração da sessão não é definida. | Definir o identificador de acesso, o canal de envio e as regras de sessão. |
| DV-22 | Média | Requisitos não funcionais sem aprovação | requisitos RNF-001 a RNF-008, RNF-012 | Os RNFs "Definidos" foram deduzidos de decisões e regras de processo; o RNF-008 (celular, tablet e computador) vem das regras de QA das instruções, não de um requisito de produto. O RNF-006 exige que o histórico "permaneça disponível" enquanto o período de retenção (RNF-012) ainda é candidato. | Aprovar ou rever cada RNF e definir a retenção. |
| DV-23 | Baixa | Rastreabilidade entre documentos | PRD (casos de uso); requisitos (RN, RNF) | O PRD diz que cada caso de uso é detalhado por RF, RN e RNF, mas só os RFs são organizados por caso de uso. Regras e requisitos não funcionais não indicam o caso de uso de origem. | Indicar o caso de uso em cada RN e RNF ou ajustar a afirmação do PRD. |
| DV-24 | Baixa | "Emissão" com três sentidos | glossário *Emissão*; entidades *Etiqueta* e *Evento de rastreabilidade*; requisitos | "Emissão" é o ato (glossário), a data da etiqueta (atributo) e um tipo de evento. | Distinguir os termos, por exemplo "data de emissão". |
| DV-25 | Baixa | Termos sem definição no glossário | glossário; requisitos; PRD | Termos como histórico, indicador, rastreabilidade, recebimento e perfil são usados nos documentos, mas não estão no glossário. | Definir os termos que têm significado próprio no produto. |

## Fora de docs/

| ID | Gravidade | Onde | Divergência ou conflito |
| --- | --- | --- | --- |
| DV-26 | Alta | [instruções do Copilot](../.github/copilot-instructions.md), requisitos | As instruções mandam definir "expiração após uma transferência, acesso por restaurante e gatilhos de alerta" na especificação, e não no PRD nem nos requisitos. Os requisitos já contêm essas regras (RN-013, RN-014, RN-018 a RN-021, RNF-001). |

## Pendências para acompanhar

Ordem sugerida para a próxima sessão. Os identificadores remetem à tabela.

- [ ] Definir permissões por perfil: operador, confirmação de consumo ou descarte e alcance do supervisor (DV-02, DV-03, DV-04, DV-05, DV-13, DV-15)
- [ ] Fechar o modelo de etiqueta, impressão e lote (DV-06, DV-07, DV-09, DV-11, DV-12)
- [ ] Modelar confirmação e notificações, com as regras de avisos para prazos curtos (DV-01, DV-08, DV-10)
- [ ] Definir estados e seus efeitos: bloqueio, desativação e reativação (DV-16, DV-17)
- [ ] Decidir o tratamento do histórico diante de edições do catálogo (DV-18)
- [ ] Completar o cadastro do restaurante e as credenciais (DV-19, DV-21)
- [ ] Definir manipulação e padronizar a terminologia (DV-14, DV-20, DV-24, DV-25)
- [ ] Revisar os requisitos não funcionais e a retenção (DV-22)
- [ ] Reconciliar as instruções do Copilot com os requisitos (DV-26)
- [ ] Ajustar a rastreabilidade entre PRD e requisitos (DV-23)
