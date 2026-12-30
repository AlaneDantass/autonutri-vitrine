# AutoNutri

**App de apoio alimentar em que a IA propõe o cardápio da semana e o código confere cada regra.**

> Esta é a vitrine do projeto. O código fica em um repositório privado.

| Entrada | Hoje | Plano | Progresso |
|---|---|---|---|
| <img src="telas/entrada.png" alt="Tela de entrada" width="190"> | <img src="telas/hoje.png" alt="Metas e refeições do dia" width="190"> | <img src="telas/plano.png" alt="Plano semanal" width="190"> | <img src="telas/progresso.png" alt="Evolução corporal" width="190"> |

## O problema
Montar um cardápio que respeite metas, restrições e texturas dá trabalho toda semana. Uma IA sozinha faz isso rápido, mas pode errar conta ou ignorar uma alergia.

No AutoNutri, a IA só propõe. Quem calcula, valida e recusa é o código.

## O que o app faz
- **Metas diárias** calculadas por fórmulas publicadas, sem IA.
- **Cardápio semanal** com alimentos da tabela TACO, para variar ou manter um padrão.
- **Restrições** por alergia, dieta, textura e alimentos a evitar.
- **Registro de refeições**, lista de compras e revisão da semana.
- **Exportação em PDF**, download dos próprios dados e exclusão da conta.

## Como a IA é usada

```mermaid
flowchart LR
  P[Perfil da pessoa] --> C[Código calcula as metas]
  C --> F[Filtro de alimentos permitidos]
  F -->|sem dados pessoais| G[Gemini propõe a semana]
  G --> V{Código valida}
  V -->|passou| S[Plano salvo]
  V -->|falhou| G
```

1. **Privacidade:** a IA não recebe nome, e-mail, idade, peso, altura nem texto livre.
2. **Falha segura:** alimento sem informação sobre a restrição ativa não entra no cardápio.
3. **Limite de tentativas:** se a proposta falha na validação, os erros voltam para a IA, no máximo 3 vezes.
4. **Trava de saúde:** gestantes, lactantes e pessoas com doença ou histórico de transtorno alimentar usam o modo manual, sem cardápio da IA.

## Tecnologias
React, TypeScript, Cloudflare Workers, PostgreSQL (Neon), API do Gemini, Web Push e Vitest.

## Estado
Fase 1 em testes (dezembro de 2026), com 226 testes automáticos aprovados. Ainda não foi aberto ao público.

O app não substitui nutricionista ou médico.

## Como foi feito
Idealizado e dirigido por **Alane Dantas**: escopo, regras de segurança, decisões de privacidade e testes de uso. O código foi construído com agentes de IA, com revisão antes de cada integração.

## Créditos
- Dados de alimentos: Tabela TACO, NEPA/Unicamp.
- Tela de acesso adaptada de [Simple Login Mobile Auth UI Kit](https://www.figma.com/pt-br/comunidade/file/1300432160609727073/simple-login-mobile-auth-ui-kit), de Saad Shaikh ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

## Contato
[LinkedIn](https://www.linkedin.com/in/alane-dantas/) | [GitHub](https://github.com/AlaneDantass)

As telas usam uma pessoa fictícia.
