# Lalouise

O Lalouise ajuda restaurantes a etiquetar alimentos, controlar vencimentos e
rastrear o que acontece com os alimentos etiquetados.

## Pessoas e organização

**Consultor**:
Usuário da consultoria que atua em todos os **Restaurantes** e nos catálogos.
_Avoid_: Administrador

**Supervisor**:
Usuário de um **Restaurante** responsável por acompanhar os vencimentos e gerir sua equipe.

**Colaborador**:
Usuário de um único **Restaurante** que participa da etiquetagem dos alimentos.

**Operador**:
**Consultor**, **Supervisor** ou **Colaborador** que emite, reimprime ou movimenta uma **Etiqueta** no seu âmbito de atuação.

**Restaurante**:
Cliente da consultoria onde os alimentos são etiquetados.

## Catálogo

**Catálogo global**:
Conjunto de **Produtos**, **Categorias** e tipos de armazenamento compartilhado por todos os **Restaurantes**.

**Categoria**:
Classificação de um **Produto**.

**Produto**:
Alimento do **Catálogo global**.

**Tipo de armazenamento**:
Condição de conservação de alimentos, como refrigeração ou congelamento.

**Armazenamento**:
**Tipo de armazenamento** disponível em um **Restaurante**.

**Prazo de validade**:
Duração estabelecida pelo **Consultor** para um **Produto** em um **Tipo de armazenamento**.

## Etiquetagem e rastreabilidade

**Lote**:
Unidade de rastreabilidade de um alimento em um **Restaurante**. Reúne as **Etiquetas** da emissão e das movimentações.

**Etiqueta**:
Identificação de um **Lote** em um **Armazenamento**, com **Vencimento** definido.
_Avoid_: Rótulo

**Etiqueta raiz**:
Primeira **Etiqueta** de um **Lote**. Também é folha até dar origem a uma **Movimentação**.

**Etiqueta folha**:
**Etiqueta** que ainda não foi origem de uma **Movimentação** no **Lote**.

**Cópia**:
Impressão de uma **Etiqueta**.

**Emissão**:
Criação de uma **Etiqueta** para um alimento.

**Reimpressão**:
Nova impressão de uma **Etiqueta** já emitida.

**Manipulação**:
Operação realizada sobre um alimento de um **Lote**.

**Movimentação**:
Transferência de um alimento de um **Armazenamento** para outro dentro do **Restaurante**. A etiqueta de origem fica movimentada, permanece no histórico e deixa de representar o alimento vigente para avisos.

**Evento de rastreabilidade**:
Registro datado de uma **Manipulação**, **Emissão**, **Reimpressão** ou **Movimentação** de um **Lote**, com seu responsável.

## Vencimentos

**Vencimento**:
Data e hora limite de validade de uma **Etiqueta**.

**Alimento próximo do vencimento**:
Alimento etiquetado cujo **Vencimento** se aproxima, conforme o critério definido nos requisitos.

**Alimento vencido**:
Alimento etiquetado que passou do **Vencimento**.

**Notificação**:
Aviso informativo sobre o **Vencimento** de uma **Etiqueta folha**, destinado aos **Supervisores** do restaurante do **Lote** e aos **Consultores**. Não exige confirmação.
