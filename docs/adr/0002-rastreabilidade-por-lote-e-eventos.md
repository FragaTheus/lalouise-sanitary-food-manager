# Rastreabilidade por lote e por eventos

A rastreabilidade se apoia em um lote, que reúne as etiquetas da emissão e das
movimentações de um alimento, e em eventos, que registram o que ocorreu, quando e por
quem. O lote substitui o vínculo de cada etiqueta com a anterior e permite rastrear o
alimento mesmo com várias impressões.

## Considered Options

- **Etiqueta com referência à etiqueta anterior:** foi a versão inicial. Encadeia
  movimentações, mas não agrupa as impressões de um mesmo alimento.
- **Lote sem eventos:** simplifica o cadastro, mas impede reconstruir as manipulações,
  reimpressões e movimentações e alimentar os indicadores que dependem do histórico.
  Só seria viável se outro registro durável guardasse os mesmos dados.

## Consequences

O evento de movimentação identifica as etiquetas de origem e de destino, em vez de
encadeá-las no cadastro.
