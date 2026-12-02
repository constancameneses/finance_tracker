# Decisões em aberto

Este ficheiro concentra lacunas que não foram decididas durante o briefing. Uma lacuna bloqueia work-items ou work-specs que dependam dela.

## Lacunas de produto

| Decisão | Estado | Bloqueia |
|---|---|---|
| Percentagem ou regra fixa para sugerir poupança | Em aberto | Budget and savings suggestions |
| Campos e validações dos objetivos de poupança | Em aberto | Budget and savings suggestions |
| Critério, limiar e experiência de confirmação para deteção incerta no Gmail | Em aberto | Email expense detection and confirmation |
| Comportamento ao remover uma categoria já usada | Em aberto | Expense categories and monthly totals |
| Campos exatos e recorrência das despesas, rendimentos e eventos do calendário | Em aberto | Recurring income, manual expense entry, payment calendar and status |
| Percentagem-alvo e período para despesas registadas no próprio dia | Em aberto | A avaliação de sucesso da entrada diária |
| Métrica fiável de renovações esquecidas | Adiada | Acompanhamento global de renovações; sem integração bancária não pode ser validada |
| Metas numéricas de precisão de deteção e entrega de alertas | Em aberto | Métricas de qualidade do email e do calendário |

## Lacunas técnicas

| Decisão | Estado | Bloqueia |
|---|---|---|
| Backend, base de dados e sincronização | Em aberto | Todos os work-items com dados |
| Fornecedor e configuração de alojamento/deploy | Em aberto | Deploy e operação |
| Serviço de notificações web/mobile | Em aberto | Daily reminder, payment and trial alerts |
| Configuração OAuth e permissões mínimas do Gmail | Em aberto | Gmail connection and detection |
| Estado da autenticação/sessão e proteção dos dados | Em aberto | Conta, dados sincronizados e eliminação |
| Encriptação, segredos, controlo de acesso e auditoria | Em aberto | Fluxos de conta, Gmail e dados financeiros |
| Prazo e persistência da eliminação de dados | Em aberto | Controlo de dados e conta |
| Estratégia de testes e gates antes de merge | Em aberto | Todos os work-items |
| Norma e critérios de acessibilidade | Em aberto | Interface e fluxos principais |
| Metas de desempenho | Em aberto | Sincronização, Gmail, calendários e notificações |
| Processo de deploy e rollback | Em aberto | Qualquer lançamento |

## Lacunas adiadas

- Alojamento pode continuar em aberto enquanto os documentos canónicos forem revistos.
- Testes podem ser definidos antes do primeiro work-spec de implementação.
- Acessibilidade pode ser definida antes do primeiro work-spec de UI.
- Sugestão de poupança pode ser definida antes de implementar budget/savings.
- Métrica de renovações esquecidas fica adiada até existir uma forma independente e fiável de validar cobranças.
