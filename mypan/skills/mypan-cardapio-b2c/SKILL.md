---
name: mypan-cardapio-b2c
description: "Consulta, preenche e cria a estrutura atual do Cardápio B2C no MyPan: catálogos, seções, fichas de produto, componentes B2B, variações, itens de menu e preços. Use para montar ou conferir venda ao consumidor em loja, delivery, evento ou campanha. Novos registros ficam privados ou em revisão; edição direta e publicação permanecem humanas."
---

# Cardápio B2C MyPan

Um produto B2C é uma ficha comercial que usa produtos B2B oficiais como composição. Nunca ligue um insumo ou uma receita diretamente a `b2c_product_components`.

## Escolher os registros corretos

Use os recursos gerenciais atuais:

- `b2c_catalogs`: menu por canal, como loja, delivery, evento ou campanha;
- `b2c_catalog_sections`: seções de cada catálogo;
- `b2c_product_definitions`: biblioteca canônica de produtos B2C;
- `b2c_product_components`: composição global usando `products` B2B;
- `b2c_product_variants`: variações globais, com produto B2B opcional;
- `b2c_catalog_items`: vínculo comercial da definição com um catálogo;
- `b2c_catalog_item_prices`: preço por canal;
- `b2c_catalog_item_variant_prices`: preço por variação.

O recurso legado `b2c_products` é somente consulta neste fluxo. Não o use para criar a estrutura nova.

## Levantar e preencher

1. Pesquise por nome, SKU e catálogo antes de criar. Reutilize uma definição canônica existente em vez de duplicá-la.
2. Para catálogo, obtenha `code` e `name`; complete, quando informados, descrição, canal, slug, ordem, apps de entrega, atendimento sob demanda e tema público.
3. Para definição, obtenha `sku` e `name`; complete subtítulo, descrições, categoria B2C, validade, imagens, nutricional, alergênicos, rendimento, preço-base, notas e vídeo de preparo.
4. Para cada componente, resolva o UUID em `products` e confirme a quantidade. Para variação, resolva a definição e, se houver composição própria, o produto B2B e sua quantidade.
5. Para item de catálogo, resolva catálogo, definição e seção. Depois trate preço geral, preço por canal e preço por variação nos recursos específicos.
6. Não escolha categoria tributária, alergênicos, nutricional, preço, imagem, canal ou visibilidade por suposição. Liste pendências claramente.

Categorias da biblioteca B2C usam `categories` com `scope='b2c'`. Componentes sempre usam produtos B2B ativos e inequívocos.

## Criar em ordem segura

Cada registro precisa de sua própria preparação e confirmação. Crie pais antes dos filhos:

1. catálogo e, se necessário, seção;
2. definição do produto;
3. componentes e variações;
4. item que liga definição ao catálogo;
5. preços por canal ou variação.

Para cada etapa:

1. chame `prepare_mypan_create` com o nome exato do recurso e os campos finais;
2. mostre a prévia e peça a `confirmation_text` exata;
3. encerre o turno sem chamar a ferramenta final;
4. na mensagem seguinte, se a confirmação for exata, chame `create_mypan_record` com o `actionId`;
5. leia o registro criado com `get_mypan_record` e use seu UUID oficial na próxima etapa.

Catálogos novos ficam `review`, `is_public=false` e `public_listed=false`. Definições e itens novos ficam em `review`; itens ficam `public_visible=false`. Nunca prometa que o menu já está publicado.

## Edição e publicação

Para registro existente, consulte o estado atual e produza uma proposta de alteração por campo, separando ficha global do produto e configuração específica do catálogo. As ferramentas do chat ainda não salvam edição, não mesclam duplicados, não publicam e não removem registros. Oriente a revisão em `/app/cardapio/b2c` e diga explicitamente que nada foi alterado.

## Segurança

Nunca solicite nem envie `org_id`; a sessão define organização e permissões. Somente Owner ou Manager conclui criações. Preserve `Código técnico:` quando houver falha e nunca prossiga para um filho se a leitura do pai não confirmar a criação.
