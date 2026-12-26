# Recuperação de senha com solicitação local de uso único

A recuperação de senha usa um link com token imprevisível e uma solicitação local, que
guarda apenas o resumo do token, a expiração, o uso e a revogação. Isso dá ao sistema o
controle de expirar, revogar e consumir o link uma única vez, mesmo com requisições
simultâneas. O sistema assume o envio do link, a validação e a limpeza das solicitações
antigas.

## Considered Options

- **Token autocontido:** pode carregar a expiração, mas não garante revogação nem uso
  único sem consultar estado no servidor.
- **Provedor de identidade:** poderia assumir essas garantias sem uma entidade local, mas
  delega o fluxo a um serviço externo. Não foi adotado.
