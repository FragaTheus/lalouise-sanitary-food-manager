# Requisitos do Lalouise

**Versão: 1.0**

Este documento reúne os requisitos funcionais (RF), as regras de negócio (RN) e os
requisitos não funcionais (RNF) do produto descrito no [PRD](./prd.md). Os termos
estão definidos no [glossário](../GLOSSARY.md) e as informações do domínio, no
[modelo de entidades](./entidades.md).

Este documento descreve **o que** o sistema deve fazer e garantir, sem determinar
tecnologia, arquitetura ou mecanismo. Fluxos, cenários de erro e critérios de aceite
pertencem à especificação de cada funcionalidade, que deve citar os identificadores
daqui. As decisões técnicas pertencem ao plano.

## Perfis

| Perfil | Atuação |
| --- | --- |
| Consultor | Global, em todos os restaurantes e nos catálogos. |
| Supervisor | Em um restaurante, com as permissões da sua função. |
| Colaborador | Em um restaurante. |

## Requisitos funcionais

### Acesso (UC-01)

| ID | Requisito |
| --- | --- |
| RF-001 | O sistema deve autenticar os usuários. |
| RF-002 | O sistema deve permitir que o usuário encerre seu acesso. |
| RF-003 | O sistema deve permitir que o usuário recupere sua senha por meio de um link enviado por e-mail. |
| RF-004 | O sistema deve permitir que cada usuário consulte seu perfil e edite seu nome, e-mail e senha. |

### Usuários (UC-02)

| ID | Requisito |
| --- | --- |
| RF-005 | O consultor deve poder cadastrar consultores, supervisores e colaboradores. |
| RF-006 | O supervisor deve poder cadastrar supervisores e colaboradores apenas no seu restaurante. |
| RF-007 | O consultor e o supervisor devem poder editar o nome, o e-mail e a senha de usuários, e desativá-los ou bloqueá-los. O supervisor só pode gerenciar contas com função de colaborador ou supervisor do próprio restaurante. |
| RF-008 | O consultor deve poder consultar, buscar e filtrar todos os usuários e os usuários de cada restaurante. O supervisor só pode fazê-lo para os colaboradores e supervisores do próprio restaurante. |

### Restaurantes (UC-03)

| ID | Requisito |
| --- | --- |
| RF-009 | O sistema deve permitir cadastrar restaurantes com nome, nome fantasia, CNPJ e endereço. |
| RF-010 | O sistema deve permitir editar, desativar, reativar e bloquear restaurantes. |
| RF-011 | O sistema deve permitir consultar, buscar e filtrar restaurantes e consultar seus detalhes. |

### Armazenamentos (UC-04)

| ID | Requisito |
| --- | --- |
| RF-012 | O consultor deve poder cadastrar tipos de armazenamento, editar seu nome e desativá-los ou reativá-los. |
| RF-013 | O sistema deve permitir consultar, buscar e filtrar tipos de armazenamento, inclusive a lista dos disponíveis para vínculo com um restaurante. |
| RF-014 | O consultor e o supervisor do restaurante devem poder vincular a ele um tipo de armazenamento disponível. |

### Catálogo de alimentos (UC-05)

| ID | Requisito |
| --- | --- |
| RF-015 | O consultor deve poder cadastrar categorias, editar seu nome e desativá-las ou reativá-las. |
| RF-016 | O sistema deve permitir consultar, buscar e filtrar categorias, inclusive para seleção. |
| RF-017 | O consultor deve poder cadastrar produtos, editar seu nome e sua categoria e desativá-los ou reativá-los. |
| RF-018 | O consultor deve poder vincular um tipo de armazenamento a um produto e definir ou alterar o prazo de validade dessa combinação. |
| RF-019 | O sistema deve permitir consultar, buscar e filtrar produtos, consultar seus detalhes e listá-los para seleção. |

### Etiquetas (UC-06)

| ID | Requisito |
| --- | --- |
| RF-020 | Consultores, supervisores e colaboradores devem poder emitir etiquetas, com a seleção do produto, do armazenamento do restaurante e da quantidade de cópias. |
| RF-021 | O sistema deve calcular o vencimento da etiqueta a partir do prazo de validade aplicável. |
| RF-022 | O sistema deve solicitar a impressão das cópias sem pedir nova confirmação ao operador. |
| RF-023 | Consultores, supervisores e colaboradores devem poder reimprimir uma etiqueta. |
| RF-024 | Consultores, supervisores e colaboradores devem poder movimentar um alimento para outro armazenamento do restaurante, emitindo uma nova etiqueta. |
| RF-025 | O sistema deve permitir consultar, buscar e filtrar etiquetas por restaurante e consultar seus detalhes. |

### Rastreabilidade (UC-07)

| ID | Requisito |
| --- | --- |
| RF-026 | O sistema deve registrar os eventos de manipulação, emissão, reimpressão e movimentação. |
| RF-027 | O sistema deve permitir consultar o histórico de manipulação, a rastreabilidade por lote e as movimentações por restaurante. |

### Vencimentos e notificações (UC-08)

| ID | Requisito |
| --- | --- |
| RF-028 | O sistema deve enviar avisos informativos de vencimento por etiqueta folha somente aos supervisores do restaurante do lote da etiqueta e aos consultores, que podem receber avisos de todos os restaurantes. |
| RF-031 | Supervisores devem poder consultar, buscar e filtrar notificações do próprio restaurante e consultar seus detalhes. Consultores devem poder fazer essas operações por restaurante ou para todos os restaurantes. |

Os avisos não exigem confirmação. O fluxo também não exige confirmação de consumo ou
descarte nem envia avisos sobre essas confirmações. Os requisitos RF-029 e RF-030 foram
retirados.

### Indicadores (UC-09)

| ID | Requisito |
| --- | --- |
| RF-032 | O sistema deve permitir consultar indicadores calculados a partir do histórico das etiquetas: etiquetas emitidas, alimentos próximos do vencimento e alimentos vencidos. |
| RF-033 | O sistema deve permitir buscar indicadores e filtrá-los por período e por restaurante. |

## Regras de negócio

### Acesso e organização

| ID | Regra |
| --- | --- |
| RN-001 | O consultor atua em todos os restaurantes. |
| RN-002 | Cada colaborador pertence a um único restaurante e exerce a função de colaborador ou de supervisor. O supervisor usa a mesma conta de colaborador, com as permissões da sua função. |
| RN-003 | A autorização de recuperação de senha expira, só pode ser usada uma vez e deixa de valer se for revogada. |
| RN-022 | Na gestão do restaurante, o supervisor só pode alterar contas de colaboradores e supervisores e gerenciar vínculos de armazenamento no próprio restaurante, sem alterar o cadastro do restaurante, os catálogos globais ou contas de consultores. |
| RN-023 | O bloqueio do restaurante impede o login e qualquer operação de seus colaboradores e supervisores, inclusive em sessões já abertas. O consultor mantém o acesso de gestão, mas não pode emitir, reimprimir nem movimentar etiquetas nesse restaurante. |

### Catálogos

| ID | Regra |
| --- | --- |
| RN-004 | Todos os restaurantes usam os mesmos catálogos de produtos, categorias e tipos de armazenamento. Somente o consultor os gerencia, inclusive os prazos de validade. |
| RN-005 | Todo produto tem uma categoria e pelo menos um prazo de validade, no máximo um por tipo de armazenamento. |
| RN-006 | Vincular um tipo de armazenamento a um restaurante não altera o catálogo. |

### Etiquetagem

| ID | Regra |
| --- | --- |
| RN-007 | A emissão só é possível para um armazenamento vinculado ao restaurante e para o qual o produto tenha prazo de validade. As demais combinações ficam indisponíveis. |
| RN-008 | O vencimento é a data e a hora da emissão somadas ao prazo de validade aplicável. |
| RN-009 | Alterar um prazo de validade não modifica o vencimento nem o calendário de alertas das etiquetas já emitidas. |
| RN-010 | Todas as cópias de uma emissão têm o mesmo identificador de etiqueta, o mesmo lote e o mesmo vencimento. |
| RN-011 | A emissão e a reimpressão só são registradas como concluídas após a confirmação de sucesso da impressão. Uma nova tentativa da mesma emissão não gera registro nem contagem duplicados. |
| RN-012 | A reimpressão não cria uma nova emissão nem altera o lote. |
| RN-013 | A movimentação emite uma nova etiqueta no mesmo lote, identificando o armazenamento de destino. |
| RN-014 | A movimentação que resultaria em vencimento posterior ao da etiqueta de origem é bloqueada com erro. |

### Rastreabilidade

| ID | Regra |
| --- | --- |
| RN-015 | Cada evento registra o lote, o responsável, a data e a hora. A etiqueta é registrada quando aplicável e, na movimentação, as etiquetas de origem e de destino. |
| RN-016 | As impressões e as reimpressões registram a quantidade de cópias. |
| RN-017 | Os indicadores contam cada emissão uma vez, independentemente da quantidade de cópias ou de reimpressões. |

### Vencimentos

| ID | Regra |
| --- | --- |
| RN-018 | O indicador de alimentos próximos do vencimento inclui os itens a partir de três dias antes de vencer. |
| RN-019 | Para cada etiqueta folha, os destinatários do RF-028 são notificados seis horas antes do vencimento e no momento do vencimento. |
| RN-020 | A primeira etiqueta do lote é a raiz e também é folha enquanto não der origem a uma movimentação. Após uma movimentação, a etiqueta de origem permanece no histórico e deixa de gerar avisos; a de destino é folha enquanto não for origem de outra movimentação. Os avisos usam o vencimento da própria folha. |
| RN-021 | Cada destinatário recebe no máximo um aviso antecipado e um aviso no vencimento por etiqueta. Cópias e reimpressões não geram avisos adicionais, e não há lembretes após o vencimento. |
| RN-024 | O fuso horário de São Paulo (Brasil) rege vencimentos e avisos. |

## Requisitos não funcionais

Os requisitos **Definidos** decorrem de decisões já tomadas para o produto. Os
**Candidatos** ainda precisam de critério mensurável e aprovação do responsável pelo
projeto antes de serem considerados requisitos. Nenhum deve citar tecnologia.

| ID | Categoria | Requisito | Situação |
| --- | --- | --- | --- |
| RNF-001 | Segurança | Cada perfil só acessa as informações e as operações da sua atuação, e os dados de um restaurante não ficam visíveis a outros restaurantes. | Definido |
| RNF-002 | Segurança | Senhas e autorizações de recuperação não são armazenadas nem registradas de forma recuperável. | Definido |
| RNF-003 | Integridade | O uso de uma autorização de recuperação e a troca da senha ocorrem de forma indivisível, mesmo com tentativas simultâneas. | Definido |
| RNF-004 | Integridade | Operações repetidas, como uma nova tentativa de impressão, não duplicam registros. | Definido |
| RNF-005 | Auditabilidade | Cada registro identifica o autor e o momento da criação e da última alteração. | Definido |
| RNF-006 | Rastreabilidade | O histórico permanece disponível para consulta em visitas sanitárias, mesmo quando a etiqueta física for perdida. | Definido |
| RNF-007 | Usabilidade | A emissão exige apenas a seleção de produto, armazenamento e quantidade de cópias. | Definido |
| RNF-008 | Usabilidade | As telas funcionam em celular, tablet e computador. | Definido |
| RNF-009 | Desempenho | Tempo máximo para solicitar a impressão após a emissão. | Candidato |
| RNF-010 | Disponibilidade | Disponibilidade mínima durante o funcionamento dos restaurantes. | Candidato |
| RNF-011 | Recuperabilidade | Limites aceitáveis de perda de dados e de tempo de recuperação. | Candidato |
| RNF-012 | Retenção | Período de conservação dos registros sanitários. | Candidato |
| RNF-013 | Compatibilidade | Navegadores e dispositivos suportados. | Candidato |

## Questões em aberto

- **Restaurantes:** detalhar as permissões de gestão, os efeitos da desativação e
  as transições a partir do bloqueio.
- **Usuários:** definir os efeitos de desativar e bloquear uma conta, as transições
  permitidas e confirmar se o supervisor pode alterar a senha de outras contas.
- **Aviso antecipado fora da janela:** definir na especificação o que acontece quando
  uma etiqueta é emitida, inclusive por movimentação, após o momento previsto para o
  aviso de seis horas.
- **Tempo de vida da recuperação de senha e retenção das solicitações:** definir na
  especificação de autenticação.
