# Prazos de validade como mapa do produto

O produto guarda a categoria e um mapa de tipo de armazenamento para duração, sem uma
entidade separada para cada prazo. O prazo é configurado como parte do produto e não
precisa de identidade ou auditoria própria. O mapa é uma estrutura de dados, não um hash
criptográfico.

## Considered Options

- **Entidade intermediária por prazo:** daria identidade e auditoria a cada prazo e
  facilitaria consultas por tipo de armazenamento, mas acrescenta uma entidade sem
  comportamento próprio.
- **Mapa persistido em coluna de documento:** dificulta a integridade referencial com os
  tipos de armazenamento e a unicidade por produto e tipo. O mapa deve ser persistido
  de forma relacional, com referências e unicidade por produto e tipo.

## Consequences

Alterar um prazo vale só para emissões futuras, porque cada etiqueta grava o prazo
aplicado e o vencimento.
