# Finance Tracker

O Finance Tracker ajuda uma pessoa a acompanhar despesas do dia a dia, pagamentos futuros e possibilidades de poupança.

## Conhecimento do projeto

Lê os documentos canónicos antes de iniciar qualquer trabalho:

- [Propósito e utilizadores](docs/canonical/product-purpose-and-users.md)
- [Âmbito e regras de negócio](docs/canonical/scope-and-business-rules.md)
- [Diretrizes de engenharia](docs/canonical/engineering-guardrails.md)
- [Decisões em aberto](docs/canonical/open-decisions.md)

## Fluxo de trabalho

Segue as regras Spec-Driven Development descritas em [Diretrizes de engenharia](docs/canonical/engineering-guardrails.md).

## Estrutura documental prevista

```text
docs/
├── canonical/
│   ├── product-purpose-and-users.md
│   ├── scope-and-business-rules.md
│   ├── engineering-guardrails.md
│   └── open-decisions.md
├── work-tracks/
│   ├── daily-spending-and-budgeting.md
│   └── email-calendar-and-renewals.md
├── work-items/
│   └── nine atomic work items
└── work-specs/      # A escrever depois da revisão dos work-items
```

As decisões deixadas em aberto são registadas nos documentos canónicos como lacunas, em vez de serem preenchidas silenciosamente com suposições.

## Protótipo visual

- [Prototipo Finance Tracker C1/C2](prototypes/finance-tracker-concept.html)

O protótipo permite comparar:

- **C1 — Entrada rápida:** modal compacto para criar uma despesa rapidamente.
- **C2 — Formulário completo:** formulário maior com data, notas e pré-visualização.

Os dados e interações são apenas demonstrativos; não existe persistência nesta fase.
