# Âmbito e regras de negócio

## Incluído na primeira versão

- Ligação ao Gmail para detetar compras, faturas, subscrições e datas de fim de períodos experimentais.
- Registo manual de despesas que não aparecem no email.
- Duas abas/origens de fundos para despesas: **Salário** e **Cartão-refeição**.
- Categorias de despesas predefinidas e editáveis, com possibilidade de criar categorias.
- Registo manual do salário e de outros rendimentos, com repetição mensal opcional.
- Totais mensais de despesas por categoria, por origem de fundos e no conjunto.
- Vista de orçamento que mantém separados os fundos do salário e do cartão-refeição.
- Sugestão ajustável de poupança baseada nos rendimentos registados e nas despesas pagas com o salário.
- Calendário interativo com datas de vencimento de faturas/subscrições e datas de fim de períodos experimentais.
- Lembrete diário de despesas e alertas de pagamentos/períodos experimentais no mobile e nos browsers.

## Explicitamente fora do âmbito

- Ligação a contas bancárias ou cartões de pagamento, incluindo o cartão-refeição.
- Pagamento de faturas ou subscrições dentro da app.
- Cancelamento de subscrições dentro da app. A app mostra detalhes e envia lembretes; a pessoa cancela noutro local.

## Origens de fundos e despesas

- Cada despesa pertence a **Salário** ou **Cartão-refeição**.
- A aba do cartão-refeição serve para organizar despesas; não significa que exista ligação direta ao cartão.
- Se um email não identificar a origem dos fundos, associar a despesa a **Salário** por omissão. A pessoa poderá corrigi-la depois.
- Manter os fundos do cartão-refeição separados; não os apresentar como poupança disponível do salário.
- As categorias iniciais, editáveis, são: casa, supermercado, refeições, transportes, saúde, compras, lazer, contas, subscrições e outros.

## Rendimentos, orçamento e poupança

- A pessoa introduz manualmente o salário e outros rendimentos; a repetição mensal é opcional.
- O cálculo inicial de uma sugestão de poupança baseia-se nos rendimentos mensais registados menos as despesas pagas com o salário.
- Só um saldo positivo pode ser considerado para uma sugestão de poupança.
- A proporção desse saldo a sugerir, o tratamento de faturas futuras, os dados dos objetivos e a explicação do cálculo são **decisões em aberto**. Não inventar uma percentagem por omissão nem apresentar o saldo total como uma recomendação confirmada.
- As despesas do cartão-refeição não aumentam nem diminuem o saldo de poupança baseado no salário.

## Comportamento do Gmail e controlo de dados

- O Gmail é o único fornecedor de email suportado na primeira versão.
- Exigir autorização explícita da pessoa. Usar acesso apenas de leitura: nunca enviar, alterar ou apagar emails.
- Detetar apenas emails novos depois da ligação; não importar mensagens antigas.
- Adicionar automaticamente uma despesa do email apenas quando fornecedor, valor e data forem identificados com confiança suficiente. Pedir confirmação nos casos incertos.
- A pessoa pode editar uma despesa importada, incluindo a categoria e a origem dos fundos.
- Desligar o Gmail interrompe novas deteções, mas mantém os registos de despesas já importados. Apagar dados importados é uma ação separada.
- Apagar a conta da app elimina os rendimentos, despesas, categorias, objetivos e dados associados provenientes do email.
- O prazo exato de eliminação, o tratamento das cópias de segurança e a retenção de registos operacionais são **requisitos de privacidade em aberto**.

## Calendário e lembretes

- O calendário inclui datas de vencimento de faturas/subscrições e datas de fim de períodos experimentais.
- Um pagamento pode ser marcado como **pendente** ou **pago**.
- Alertas de faturas/subscrições: 3 dias antes e no dia do vencimento.
- Alertas de períodos experimentais: 7 dias antes, 3 dias antes e no dia do fim.
- A pessoa escolhe a hora de um lembrete diário para registar despesas. Pode abrir o registo de despesas ou ignorar/dispensar o lembrete.
- Os lembretes diários e os alertas do calendário devem estar disponíveis no mobile e no browser.
