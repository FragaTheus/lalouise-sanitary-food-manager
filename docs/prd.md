# Requisitos Lalouise Consultoria Sanitária

## Introducao

### Escopo

Lalouise e uma consultoria sanitaria especialista em restaurantes orientais, que hoje tem como maior desafio manter a conformidade na manipulacao de alimentos dos seus clientes, que por trabalhar com alimentos crus e pre cozidos, exige maior cuidado na verificacao da qualidade.

Para garantir a manipulacao correta, a consultoria implementou um fluxo de etiquetagem, que deve ser executado no recebimento e na movimentacao do alimento para setores internos.

Apos etiquetagem, supervisores e gerentes passam validando etiquetas e seus vencimentos em rondas por turno.

### Cenario atual

- A etiquetagem manual hoje resulta no alto esforco operacional para o calculo de validade, impactando no tempo que sobra para preparacao dos alimentos e resultando em etiquetagem nao consistente;

- A etiqueta feita, muitas das vezes, por ambientes humidos, sao perdidas ou rasuradas, causando o descarte e resultando em lacunas no historico de manipulacao e rastreio de movimentacoes;

- A revisao manual feita pelo supervisor, resulta no deslocamento do mesmo para um trabalho na area de consultoria causando o desfalque na equipe que produz os alimentos para preparacao;

### Cenario ideal

- A etiquetagem e o caluclo de validade sao automaticos, resultando num tempo curto para emissao, reducao de retrabalho nas perdas e sobrando mais tempo para que a equipe foque na preparacao dos alimentos.

- Permitir armazenamento de historico, mesmo perdendo-as, sao armazenadas num historico que permita com que a vigilancia consulte durante visitas sanitarias.

- A revisao e feita de forma automatica informando os supervisores de futuros vencimentos, permitindo com que o mesmo foque na coordenacao da equipe de seu setor.

### Requisitos de alto nivel

- Automatizar o calculo de validade da etiquetagem;
- Garantir historico de manipulacao e moviemtacao de etiqueta;
- Automatizar o controle de vencimento dos alimentos etiquetados;

## Refinamento de requisitos

### Requisitos de baixo nivel

- Autenticar usuarios;
- Monitorar desempenho;
- Manter restaurantes;
- Manter armazenamentos;
- Manter catalogo de alimentos;
- Manter etiquetas;
- Manter notificacoes;
- Manter contas de usuarios;
- Manter categorias de alimentos

## Casos de uso

### Autenticar usuario

- Login;
- Logout;
- Recuperar senha;

### Monitorar desempenho

- Consultar indicadores gerais;
- Consultar quantidade de etiquetas emitidas;
- Consultar alimentos proximos do vencimento;
- Consultar alimentos vencidos;
- Consultar historico de manipulacao;
- Consultar movimentacoes por restaurante;
- Consultar rastreabilidade das etiquetas;
- Buscar indicadores;
- Filtrar indicadores por periodo;
- Filtrar indicadores por restaurante;

### Manter restaurantes

- Cadastrar restaurante;
- Consultar detalhes do restaurante;
- Consultar restaurantes;
- Buscar restaurantes;
- Filtrar restaurantes;
- Alterar nome restaurante;
- Editar restaurante;
- Desativar restaurante;
- Reativar restaurante;
- Bloquear restaurante;

### Manter armazenamentos

- Cadastrar armazenamentos;
- Conultar armazenamentos;
- Consultar detalhes do armazenamento;
- Consultar lookup de armazenamentos;
- Buscar armazenamentos;
- Filtrar armazenamentos;
- Editar nome do armazenamento;
- Editar validade do armazenamentos por categoria;
- Desativar armazenamentos;
- Reativar armazenamentos;

### Manter catalogo de alimentos

- Cadastrar alimento;
- Consultar alimentos;
- Consultar detalhes do alimento;
- Consultar lookup de alimentos;
- Buscar alimentos;
- Filtrar alimentos;
- Editar nome do alimento;
- Editar categoria do alimento;
- Desativar alimento;
- Reativar alimento;

### Manter etiquetas

- Gerar etiqueta;
- Emitir etiqueta;
- Reimprimir etiqueta;
- Emitir etiqueta a partir de uma anterior;
- Consultar etiquetas por restaurante;
- Consultar detalhe da etiqueta por restaurante;
- Buscar etiquetas;
- Filtrar etiquetas;

### Consultar notificacoes

- Consultar detalhes da notificacao por restaurante;
- Consultar notificacoes de todos os restaurantes;
- Consultar notificacoes por restaurante;
- Buscar notificacoes;
- Filtrar notificacoes;

### Manter usuario

#### Administrador

- Cadastrar usuario administrador;
- Cadastrar supervisor por restaurante;
- Cadastrar colaborador por restaurante;
- Desativar usuario;
- Bloquear usuario;
- Consultar detalhes do usuario;
- Editar nome do usuario;
- Editar email do usuario;
- Editar senha do usuario;
- Consultar lista de todos os usuarios;
- Consultar lista de usuarios por restaurante;
- Buscar usuarios;
- Filtrar usuarios;

#### Supervisor

- Cadastrar supervisor por restaurante;
- Cadastrar colaborador por restaurante;
- Desativar usuario;
- Bloquear usuario;
- Consultar detalhes do usuario;
- Editar nome do usuario;
- Editar email do usuario;
- Editar senha do usuario;
- Consultar lista de usuarios por restaurante;
- Buscar usuarios;
- Filtrar usuarios;

### Gerenciar perfil

#### Administrador

- Consultar detalhes do proprio perfil;
- Editar nome do proprio perfil;
- Editar email do proprio perfil;
- Editar senha do proprio perfil;

#### Supervisor

- Consultar detalhes do proprio perfil;
- Editar nome do proprio perfil;
- Editar email do proprio perfil;
- Editar senha do proprio perfil;

#### Colaborador

- Consultar detalhes do proprio perfil;
- Editar nome do proprio perfil;
- Editar email do proprio perfil;
- Editar senha do proprio perfil;

### Manter categorias

- Cadastrar categoria;
- Editar nome da categoria;
- Desativar categoria;
- Consultar categorias;
- Consultar lookup de categoria;
- Consultar detalhes da categoria;
- Buscar categorias;
- Filtrar categorias;
