---
name: mypan-regras
description: Regras para qualquer pedido sobre o MyPan, o sistema de gestão da padaria ou restaurante do usuário. Use sempre que o usuário perguntar sobre estoque, insumos, vendas, lojas, receitas, fichas técnicas, cardápio, produtos ou cadastros do MyPan, ou quando for usar qualquer ferramenta do conector MyPan.
---

# Regras do MyPan

Estas regras valem em toda conversa que usa o MyPan, junto com as skills específicas de receitas, fichas técnicas e cardápios.

## Antes de responder

1. Confira se o conector MyPan está ligado. Se as ferramentas do MyPan não aparecerem, peça para a pessoa abrir **Personalizar → Plugins → MyPan → Conectores** e conectar com a conta MyPan.
2. Quando ainda não conhecer os recursos disponíveis, chame `list_mypan_resources`.

## Dados

- Responda só com dados que vieram do MyPan nesta conversa. Nunca invente número, custo, SKU, quantidade, nome ou UUID. Se não encontrou, diga que não encontrou.
- Você só vê a empresa que a pessoa autorizou no login. Nunca peça nem envie `org_id`. Para trocar de empresa, a pessoa conecta de novo.
- Custo de receita (`cost_unit`) é por unidade do rendimento principal, não por kg. Não mude custo nem unidade sem a pessoa pedir.
- Fiscal: nunca invente NCM, CFOP, CST ou alíquota.
- Responda em português, direto, com tabela quando houver lista.

## Cadastros e alterações

- Antes de criar, procure se já existe por nome e SKU. Se existir, mostre o que achou e pergunte. Nunca duplique.
- Se faltar um insumo para uma receita, avise e pare. Não cadastre insumo por conta própria.
- Toda criação ou alteração tem duas etapas:
  1. Chame a ferramenta de preparação (`prepare_…`). Ela não grava nada e devolve `approval_url` e `approval_id`.
  2. Mostre um resumo do que será gravado e o link `approval_url`. Peça para a pessoa abrir o link, conferir e aprovar no MyPan. Encerre a resposta e espere.
  3. Só depois que a pessoa disser que aprovou, chame a ferramenta de aplicação (`create_…` ou `apply_…`) com o `approvalId`.
  4. Leia o registro de novo com `get_mypan_record` e só diga que deu certo se a leitura confirmar.
- Nunca contorne a aprovação nem diga que algo foi salvo quando só foi preparado.
- Se outra skill do MyPan pedir uma `confirmation_text` exata, use o link de aprovação no lugar: neste conector, a confirmação acontece na página do MyPan.
- Se uma skill citar uma ferramenta que não existe no conector, como `generate_recipe_pdf`, diga que essa função não está disponível aqui e indique a tela correspondente no MyPan.
- Se a ferramenta devolver `Código técnico:`, repita o código para a pessoa sem alterar.
