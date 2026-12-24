# Lalouise Constitution

## Core Principles

### I. Produto orientado pelo PRD

O [PRD da Lalouise](../../docs/prd.md) define o que o produto deve resolver. Cada
especificação deve identificar o requisito de origem, descrever como atendê-lo e definir
critérios de aceite verificáveis. Uma mudança na validade de etiquetas deve explicitar quais
cenários de vencimento os testes vão verificar.

Se o escopo mudar, a equipe deve alinhar o PRD e a especificação antes de implementar.
Cada mudança deve atualizar a documentação afetada no mesmo PR para manter as decisões
rastreáveis.

### II. Monólito modular por funcionalidade

A API Spring Boot deve organizar cada funcionalidade em um módulo com três pacotes:

- `domain`: a entidade JPA é a própria entidade de domínio. O acoplamento a JPA e Lombok
  é deliberado; não duplicar a entidade apenas para separar persistência e domínio.
- `service`: o serviço executa o caso de uso. Seus DTOs de entrada e saída pertencem a
  este pacote e definem o contrato consumido pelo controller.
- `controller`: o controller recebe a requisição, chama o serviço e usa os DTOs dele,
  sem criar um segundo contrato para os mesmos dados.

Reservar `shared` da API para recursos transversais, como segurança e tratamento de
exceções. Regras específicas devem permanecer no módulo que responde por elas.

### III. Relacionamentos exclusivos do serviço

**Somente a camada `service` pode resolver e alterar vínculos entre entidades.**
Os mapeamentos JPA ficam nas entidades, mas cabe ao serviço buscar as entidades envolvidas,
validar o vínculo e criá-lo, substituí-lo ou removê-lo. Essa responsabilidade não pode ser
transferida ao controller, DTO, conversor ou entidade.

Por exemplo, ao receber o identificador de um restaurante, o serviço deve localizar e
validar o restaurante antes de associá-lo à etiqueta. Isso mantém a mesma validação para
todos os pontos de entrada.

### IV. Frontend por funcionalidade e escopo de reúso

O frontend Angular deve agrupar o código por funcionalidade, como no backend. Componentes
devem ser standalone e preservar a renderização no servidor e a hidratação no cliente.

- O `shared` global da UI deve conter componentes genéricos que definem apenas layout e
  espaços para conteúdo. Não pode implementar fluxos, ações ou regras de funcionalidades.
- Cada funcionalidade deve ter seu próprio `shared` para os componentes reutilizados
  internamente. Componentes locais implementam o comportamento e preenchem o layout global.

Assim, alterar um fluxo local não exige alterar a estrutura visual usada por outras telas.

### V. TDD com aprovação explícita

Para cada conjunto de testes de uma funcionalidade ou correção, seguir esta ordem:

1. **RED:** escrever os testes primeiro, executá-los e apresentar ao responsável pelo
   projeto os casos, os resultados esperados e a falha observada. Erros de configuração
   não demonstram o comportamento ausente.
2. **Aprovação:** parar e aguardar a aprovação explícita do responsável para esse conjunto.
   Não escrever código de produção antes dela.
3. **GREEN:** implementar o necessário para os testes passarem e apresentar o resultado.
4. **Refatoração:** melhorar a implementação sem alterar o comportamento e executar
   novamente os testes afetados, mantendo-os verdes.

Em refatoração pura, apresentar testes de caracterização já verdes e obter a mesma
aprovação antes de alterar o código. Não provocar uma falha artificial. A aprovação
prévia protege o comportamento esperado e não substitui a homologação manual em `QA`.

## Ambiente e ferramentas

Docker e Docker Compose devem gerenciar três contêineres separados na pilha da aplicação:
um para a UI Angular, um para a API Spring Boot e um para o banco PostgreSQL.

O Flyway deve versionar as alterações de esquema. Usar H2 para testes rápidos de
persistência. Nos testes de integração real, usar Testcontainers para iniciar um
PostgreSQL temporário e aplicar as migrações Flyway. Esse banco de teste é independente
do PostgreSQL do Compose: passar em H2 não comprova compatibilidade com PostgreSQL.

Antes de escrever código com Angular, Tailwind CSS ou Spring Boot, usar a skill
correspondente a cada tecnologia envolvida. Se uma skill necessária estiver indisponível,
interromper a implementação afetada e informar qual falta. A instalação de uma dependência
da aplicação não equivale à disponibilidade da skill.

## Fluxo de entrega e QA

### Branches e integração

Criar as branches de trabalho a partir de `QA`: `feature/*` para funcionalidades,
`fix/*` para corrigir defeitos e `refac/*` para mudar a implementação sem alterar o
comportamento observado. Integrar essas branches por pull request (PR) para `QA`.
Somente `QA` pode ser promovida por PR para `main`. É proibido enviar alterações
diretamente para `QA` ou `main`.

Antes do merge em `QA`, registrar no PR os testes e builds aprovados de cada aplicação
afetada, executados na respectiva raiz:

- API (`api/`): `./gradlew test` e `./gradlew build`.
- UI (`ui/`): `npm test -- --watch=false` e `npm run build`.

Se houver mudança no banco, exigir também evidência de que as migrações Flyway foram
aplicadas com sucesso no PostgreSQL.

### Quatro categorias obrigatórias de QA

Cada funcionalidade pronta deve obter aprovação nas quatro categorias abaixo. Registrar
os resultados separadamente no PR de promoção, com evidências da versão testada em `QA`.
Cobrir o fluxo principal e um cenário de erro ou limite aplicável da especificação,
indicando o resultado esperado e o observado.

1. **Isolados.** Testar a lógica de cada serviço com JUnit e Mockito. No Angular, testar
   isoladamente a lógica e os componentes com Vitest antes dos testes de caixa-preta.
2. **Integrados.** Testar a colaboração de cada serviço com dependências simuladas usando
   JUnit e Mockito. Separadamente, verificar a integração real com PostgreSQL e Flyway via
   Testcontainers. Não simular o que o teste de integração pretende comprovar.
3. **Caixa-preta.** Verificar pela interface o layout e o comportamento em celular, tablet
   e desktop. Conferir também as telas e os componentes consumidores afetados para detectar
   quebras visuais e funcionais.
4. **E2E.** Executar e registrar as quatro modalidades a seguir para cada funcionalidade:
   - **Somente frontend:** exercitar a UI no navegador com a API simulada.
   - **Somente backend:** exercitar a API por HTTP com dependências externas simuladas.
   - **Integrado sem UI:** executar um script contra a API e o PostgreSQL reais no Compose.
   - **Integrado com UI:** percorrer o fluxo no navegador com UI, API e PostgreSQL reais
     no Compose.

As quatro modalidades aprovam apenas a categoria E2E. Nenhuma substitui os testes
isolados, integrados ou de caixa-preta.

### Homologação e promoção

Somente após todos os testes passarem e as quatro categorias serem aprovadas, o
responsável pelo projeto deve testar pessoalmente a funcionalidade em `QA`. A promoção
para `main` exige o aceite manual explícito dele no PR.

Falha, evidência obrigatória ausente ou aprovação pendente bloqueia a passagem pela
etapa correspondente. Após uma correção, repetir as verificações afetadas e registrar
os novos resultados antes de prosseguir para a homologação.

## Governance

Esta constituição prevalece sobre práticas conflitantes de desenvolvimento. Em cada PR,
o revisor deve verificar a conformidade com os princípios, a especificação aplicável,
as aprovações e as evidências exigidas para a etapa. Conflitos devem ser resolvidos antes
do merge, por ajuste da proposta ou por emenda aprovada.

Toda emenda exige PR com justificativa, regras afetadas, impacto, transição necessária
e aprovação explícita do responsável pelo projeto. Preservar a data de ratificação,
atualizar a data da última alteração e aplicar versionamento semântico:

- **MAJOR:** remoção ou redefinição incompatível de princípio ou regra de governança.
- **MINOR:** novo princípio, nova seção ou ampliação material compatível.
- **PATCH:** esclarecimento, correção de redação ou ajuste sem mudança de obrigação.

**Version**: 1.0.0 | **Ratified**: 2026-12-23 | **Last Amended**: 2026-12-23
