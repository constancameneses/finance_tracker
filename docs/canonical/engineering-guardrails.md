# Diretrizes de engenharia

Estas são restrições válidas para todo o projeto. Os work-specs podem acrescentar detalhes específicos da tarefa, mas não devem contradizer este documento silenciosamente.

## Direção tecnológica

- Criar aplicações web e mobile.
- Usar TypeScript com Expo/React Native, partilhando o máximo possível entre plataformas.
- Manter os dados da pessoa sincronizados entre web e mobile.
- Usar início de sessão com Google para a conta da app.
- Backend, base de dados, alojamento, serviços de notificações e destinos de deploy específicos permanecem **em aberto**. Não escolher fornecedores antes de rever esta decisão.

## Fluxo Spec-Driven Development

1. Ler os documentos canónicos antes de planear ou implementar uma tarefa.
2. Organizar resultados maiores como work-tracks.
3. Dividir o trabalho em work-items que caibam numa execução de agente, com critérios de aceitação explícitos e testáveis.
4. Escrever e rever o work-spec correspondente antes de programar.
5. Registar decisões por resolver que bloqueiem o work-item; não adivinhar o comportamento do produto.
6. Implementar apenas o que o work-spec aprovado pede. Não acrescentar funcionalidades nem âmbito não pedidos.
7. Atualizar a documentação diretamente relacionada quando uma decisão aprovada mudar.

Não iniciar work-specs nem implementação antes da revisão dos documentos canónicos. Uma decisão adiada pode ser registada como lacuna em aberto, mas continua a bloquear qualquer trabalho que dependa dela.

## Segurança e privacidade

- Implementar autenticação, ligação ao Gmail, controlos de dados e eliminação conforme as regras em [Âmbito e regras de negócio](scope-and-business-rules.md).
- Proteção da autenticação/sessão, encriptação, gestão de segredos, controlo de acesso, retenção de cópias de segurança e requisitos de registo/auditoria estão **em aberto** e devem ser resolvidos antes de implementar fluxos de conta ou dados de email.
- Não incluir dados financeiros ou de email reais em dados de teste, registos, capturas de ecrã ou commits.

## Testes, acessibilidade, desempenho e deploy

Os pontos seguintes estão intencionalmente **em aberto** e devem ser decididos antes de começar a implementação correspondente:

- Estratégia de testes e verificações obrigatórias antes de aceitar alterações.
- Norma de acessibilidade e critérios de aceitação mensuráveis.
- Metas de desempenho e condições de medição.
- Alojamento, canais de lançamento e processo de deploy/rollback.

Não afirmar que estas áreas cumprem uma norma ou meta até que esta seja escolhida e verificada.
