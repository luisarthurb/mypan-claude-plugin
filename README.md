# MyPan para o Claude

Consulte e cadastre dados da sua padaria ou restaurante no MyPan: estoque, vendas, receitas, fichas técnicas e cardápios B2B e B2C. Toda gravação passa pela sua aprovação no MyPan.

O plugin fica em [`mypan/`](mypan/README.md) e traz o conector MyPan, as skills de receitas,
fichas técnicas e cardápios e as regras de uso. Este repositório é gerado a partir do código do MyPan; não edite aqui.

## Instalar

No claude.ai ou no app do Claude para computador:

1. Abra **Personalizar → Plugins → Adicionar → Adicionar marketplace** e cole `luisarthurb/mypan-claude-plugin`.
2. Instale o plugin **MyPan**.
3. Abra o plugin, vá em **Conectores** e conecte com seu login do MyPan.

No Claude Code:

```bash
claude plugin marketplace add luisarthurb/mypan-claude-plugin
claude plugin install mypan@mypan
```

Passo a passo completo: https://www.mypan.com.br/downloads/skills#claude
