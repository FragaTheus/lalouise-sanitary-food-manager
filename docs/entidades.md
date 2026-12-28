# Entidades do domínio do Lalouise

Este documento descreve o modelo de domínio complementar ao [PRD](./prd.md).
Os termos estão no [glossário](../GLOSSARY.md) e as regras que as entidades
devem respeitar, em [requisitos.md](./requisitos.md).

## Identidade e auditoria

### Entidade base (abstrata)

| Nome | Tipo |
| --- | --- |
| Identificador | Identificador |
| Data e hora de criação | Data e hora |
| Autor da criação | Autenticação |
| Data e hora da última alteração | Data e hora opcional |
| Autor da última alteração | Autenticação opcional |

A igualdade e o código de dispersão das entidades são determinados pelo identificador.

## Contas e acesso

### Autenticação (abstrata, herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Nome | Texto |
| E-mail | Texto |
| Senha protegida | Texto |
| Situação | Opção: ativa, inativa ou bloqueada |

### Consultor (herda de Autenticação)

### Colaborador (herda de Autenticação)

| Nome | Tipo |
| --- | --- |
| Restaurante | Restaurante |
| Função | Opção: colaborador ou supervisor |

### Sessão (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Conta | Autenticação |
| Início | Data e hora |
| Expiração | Data e hora |
| Encerramento | Data e hora opcional |

### Solicitação de recuperação de senha (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Conta | Autenticação |
| Resumo do token | Texto |
| Expiração | Data e hora |
| Utilização | Data e hora opcional |
| Revogação | Data e hora opcional |

A solicitação representa um link temporário enviado à conta, não uma sessão.
Apenas o resumo do token é persistido. As regras de uso estão em
[RN-003](./requisitos.md#acesso-e-organização) e a decisão em
[ADR 0003](./adr/0003-recuperacao-de-senha-com-solicitacao-local.md).

## Catálogos globais

### Categoria (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Nome | Texto |
| Situação | Opção: ativa ou inativa |

### Produto (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Nome | Texto |
| Categoria | Categoria |
| Prazos de validade por tipo de armazenamento | Mapa: Tipo de armazenamento → Duração |
| Situação | Opção: ativo ou inativo |

O mapa tem no máximo uma duração por tipo de armazenamento
([RN-005](./requisitos.md#catálogos)). A duração é o **prazo de validade**; o
**vencimento** é calculado e gravado na etiqueta. A decisão está no
[ADR 0001](./adr/0001-prazos-de-validade-no-produto.md).

### Tipo de armazenamento (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Nome | Texto |
| Situação | Opção: ativo ou inativo |

## Restaurantes

### Restaurante (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Nome | Texto |
| Nome fantasia | Texto |
| CNPJ | Texto |
| Endereço | Endereço |
| Situação | Opção: ativo, inativo ou bloqueado |

### Armazenamento do restaurante (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Restaurante | Restaurante |
| Tipo de armazenamento | Tipo de armazenamento |

## Etiquetagem e rastreabilidade

### Lote (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Produto | Produto |
| Restaurante | Restaurante |

Um lote pode reunir várias etiquetas. Cada etiqueta pertence a um único lote, e
seu armazenamento deve pertencer ao restaurante desse lote. A decisão está no
[ADR 0002](./adr/0002-rastreabilidade-por-lote-e-eventos.md).

### Etiqueta (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Lote | Lote |
| Armazenamento | Armazenamento do restaurante |
| Prazo aplicado | Duração |
| Emissão | Data e hora |
| Vencimento | Data e hora |

A etiqueta não referencia a etiqueta anterior. Suas regras de emissão,
reimpressão e movimentação estão em [RN-007 a RN-014](./requisitos.md#etiquetagem).

### Evento de rastreabilidade (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Lote | Lote |
| Etiqueta | Etiqueta opcional; obrigatória para emissão, reimpressão e movimentação |
| Etiqueta de origem | Etiqueta; obrigatória apenas para movimentação |
| Tipo de evento | Opção: manipulação, emissão, reimpressão ou movimentação |
| Responsável | Autenticação |
| Ocorrência | Data e hora |
| Quantidade de cópias | Número inteiro positivo; obrigatório apenas para emissão e reimpressão |

Na movimentação, a etiqueta principal é a de destino, e as duas etiquetas
pertencem ao lote do evento. A manipulação pode ser registrada sem etiqueta. Os
registros estão em [RN-015 e RN-016](./requisitos.md#rastreabilidade).

A primeira etiqueta do lote é a raiz. Uma etiqueta é folha se ainda não aparece
como origem em um evento de movimentação do lote. Assim, a raiz também é folha
até a primeira movimentação, sem que a etiqueta precise referenciar sua antecessora.

### Notificação (herda de Entidade base)

| Nome | Tipo |
| --- | --- |
| Etiqueta | Etiqueta que era folha no momento do aviso |
| Destinatário | Autenticação de supervisor do restaurante do lote ou de consultor |
| Tipo de aviso | Opção: antecipado ou no vencimento |
| Mensagem | Texto |
| Data e hora da notificação | Data e hora |

O lote e o restaurante da notificação são os da etiqueta. Não há mais de uma
notificação do mesmo tipo para a mesma etiqueta e destinatário. A notificação é
informativa e não exige confirmação.
