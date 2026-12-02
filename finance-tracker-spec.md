# Especificação — Finance Tracker

*Rascunho com base nas decisões da conversa.*

## 1. Problema

As despesas do dia a dia são fáceis de esquecer, o que torna difícil perceber para onde vai o salário, planear os pagamentos futuros e decidir quanto é possível poupar. Ao mesmo tempo, compras, subscrições e períodos experimentais anunciados por email podem passar despercebidos e resultar em cobranças inesperadas.

O produto deve reunir estas informações e ajudar a pessoa a manter o orçamento atualizado e a antecipar pagamentos.

## 2. Utilizador principal

Uma pessoa que gere o próprio salário e despesas e quer controlo detalhado, categorias e relatórios. A primeira versão é orientada a um orçamento individual.

## 3. Âmbito

### Incluído

- Ligação ao Gmail para identificar emails relacionados com compras, faturas, subscrições e períodos experimentais.
- Registo manual de despesas, incluindo gastos quotidianos que não chegam por email.
- Duas abas de despesas: **Salário** e **Cartão-refeição**. Cada despesa deve ser associada à origem de fundos correspondente.
- Categorias predefinidas, editáveis, com possibilidade de criar novas.
- Registo manual de salário e outros rendimentos, com repetição mensal opcional.
- Totais mensais por categoria, por aba e no conjunto das despesas.
- Uma visão do orçamento que mantém separados os fundos do salário e do cartão-refeição.
- Sugestões ajustáveis de quanto poderá ser reservado para objetivos de poupança, como férias.
- Calendário interativo com vencimentos e fins de períodos experimentais.
- Lembretes para vencimentos, testes grátis e registo diário de despesas.
- Autorização explícita para ligar o Gmail, opção para desligar a ligação a qualquer momento e apagar dados importados.

### Fora da primeira versão

- Ligação a contas bancárias ou cartões, incluindo o cartão-refeição.
- Pagamento de faturas dentro da app.

As duas abas organizam as despesas por origem de fundos; não implicam ligação direta ao cartão-refeição. As despesas podem ser registadas manualmente ou identificadas nos emails.

## 4. Funcionalidades e comportamento esperado

### Gmail e deteção de despesas

- A primeira versão suporta Gmail.
- A app identifica compras e subscrições nos emails.
- Regista automaticamente os casos em que a identificação é suficientemente segura; nos casos incertos, pede confirmação.
- As despesas registadas podem ser corrigidas, incluindo a categoria e a aba/origem de fundos.
- Os dados extraídos podem ser apagados, e a ligação ao Gmail pode ser desligada a qualquer momento.

### Despesas manuais e lembrete diário

- A pessoa escolhe a hora de uma notificação diária para se lembrar de registar despesas.
- A notificação permite iniciar o registo ou ser ignorada/dispensada.
- O registo permite escolher a aba **Salário** ou **Cartão-refeição** e a categoria adequada.
- Deve servir também para despesas que não chegam por email, como supermercado.

### Orçamento, categorias e poupança

- A pessoa regista manualmente o salário e outros rendimentos, podendo indicar que se repetem mensalmente.
- As despesas são organizadas por categoria. A app mostra o total mensal de cada categoria, discriminado por aba e também no total.
- A visão do orçamento mantém distintos os fundos do salário e do cartão-refeição, para não apresentar o saldo do cartão-refeição como dinheiro livre para outros objetivos.
- Com base nas receitas e despesas registadas, a app sugere um valor possível para reservar para objetivos de poupança; a pessoa pode ajustar a sugestão.
- Como não há ligação bancária ou ao cartão-refeição, as sugestões dependem dos rendimentos e despesas que estejam registados na app.

### Calendário e alertas

- O calendário mostra vencimentos de faturas e subscrições, bem como o fim de períodos experimentais.
- Ao selecionar um evento, a pessoa deve conseguir consultar os seus detalhes e acompanhar o estado do pagamento como **pendente** ou **pago**.
- Faturas e subscrições: alertas **3 dias antes** e **no dia do vencimento**.
- Períodos experimentais: alertas **7 dias antes**, **3 dias antes** e **no dia do fim**. O objetivo é dar tempo para a pessoa decidir se quer cancelar antes de uma eventual cobrança.

## 5. Como saber se está a funcionar

**Resultados prioritários escolhidos:**

1. **Mais despesas do dia a dia registadas até ao fim do dia.** Acompanhar a proporção de despesas que a pessoa regista no próprio dia e verificar se aumenta.
2. **Menos renovações ou testes grátis esquecidos.** Acompanhar quantas cobranças inesperadas resultam de renovações ou períodos experimentais esquecidos e verificar se diminuem.

Também será importante avaliar se as despesas detetadas nos emails estão corretamente classificadas, se são associadas à aba certa e se os lembretes do calendário são claros e chegam com a antecedência definida.

**Metas numéricas:** ainda por definir.

## Pontos ainda em aberto

- Que percentagem de despesas registadas no próprio dia seria uma melhoria suficiente e em que período deve ser medida?
- Como definir, em termos observáveis, uma renovação “esquecida”?
- Quais serão as categorias predefinidas?
- Que informação a pessoa define para cada objetivo de poupança e como deve a app explicar a sugestão de valor?
- O que conta como identificação “suficientemente segura” para registar uma despesa automaticamente?
- Como determinar a aba correta quando um email não deixa claro se a despesa foi paga com fundos do salário ou do cartão-refeição?
- A app deve oferecer ajuda ou um atalho para cancelar uma subscrição, ou basta alertar a pessoa?
