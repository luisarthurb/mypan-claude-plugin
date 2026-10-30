---
name: mypan-cardapio-b2b
description: Consulta, preenche e prepara a criação de produtos finais do Cardápio B2B no MyPan, com categoria, praça, receita vinculada, embalagem, validade, rendimento, descrições, alergênicos e dados operacionais. Use quando o usuário pedir para cadastrar, conferir ou revisar produto de produção ou atacado. Preços, canais, publicação e edição direta de produto existente permanecem para revisão humana.
---

# Cardápio B2B MyPan

O Cardápio B2B contém produtos finais em `products`. A tela Receitas contém fichas autônomas e sub-receitas; não duplique o mesmo item nos dois lugares.

## Consultar e evitar duplicidade

1. Carregue `list_mypan_resources` quando o catálogo de ferramentas ainda não estiver conhecido.
2. Pesquise `products` por nome ou SKU. Para um candidato inequívoco, carregue o detalhe com `get_mypan_record`.
3. Antes de criar, consulte `categories` com `scope='b2b'`, `pracas` e, quando houver vínculo técnico, `recipes`. Use somente UUIDs devolvidos pelo MyPan.
4. Se houver mais de um produto, categoria, praça ou receita plausível, mostre as opções e espere a escolha. Não adivinhe.

## Preencher a ficha do produto

Organize a coleta em um único resumo. Os campos obrigatórios são `sku` e `name`. Preencha apenas quando o usuário informar ou quando houver referência oficial inequívoca:

- apresentação: `sub`, `description`, `description_b2b`, `image_url` e `origem`;
- classificação: `category_id`, `praca_id` e `recipe_id`;
- operação: `pack_unit`, `shelf_days`, `yield_text`, `count_unit`, `unit_weight_g`, `units_per_box` e `box_label`;
- segurança: `allergens_manual`, `allergens_traces`, `diet_tags` e `nutrition`;
- estado: `status`, sabendo que o servidor força produto novo para `review`.

Não invente nutricional, alergênicos, validade, peso, rendimento ou vínculo de receita. Se algo relevante estiver ausente, marque como pendência de revisão em vez de preencher por aproximação.

## Criar com confirmação

1. Depois de resolver duplicidade e referências, chame `prepare_mypan_create` com `resource: "products"` e os campos finais.
2. Mostre a prévia devolvida e peça a `confirmation_text` exata. Não crie no mesmo turno.
3. Somente quando a próxima mensagem for exatamente a confirmação ainda válida, chame `create_mypan_record` com o `actionId`.
4. Consulte o produto criado com `get_mypan_record` usando UUID ou SKU. Só afirme sucesso se a leitura confirmar o registro.
5. Informe que o produto nasceu em `review` e inclua `/app/cardapio` para a revisão humana.

## Limites atuais

- A criação confirmada cobre o registro `products`; não cobre preços B2B, canais comerciais, publicação nem visibilidade por loja.
- Não crie `kind='main'` por meio da ferramenta de receita. A ferramenta de receita cria somente fichas autônomas `kind='sub'`.
- Para produto existente, consulte o estado atual e entregue uma proposta campo a campo. As ferramentas do chat não salvam `PATCH`, não publicam, não arquivam e não excluem. Diga “alteração preparada”, nunca “produto atualizado”.
- Se o pedido for uma sub-receita, massa, recheio, cobertura ou pré-preparo, use `mypan-receitas`.

## Segurança

A organização, o usuário e o papel vêm da sessão; nunca solicite nem envie `org_id`. Somente Owner ou Manager conclui criações. Preserve qualquer `Código técnico:` devolvido pela ferramenta.
