---
name: mypan-fichas-tecnicas
description: Confere, completa e audita fichas técnicas do MyPan, incluindo classificação, ingredientes, sub-receitas, rendimentos, preparo, validade, custo e PDF. Use quando o usuário pedir para preencher, revisar, diagnosticar ou baixar uma ficha técnica existente, ou quando precisar decidir se o cadastro pertence a Receitas ou ao Cardápio B2B. Criação de receita nova deve seguir o fluxo confirmado; edição direta de registros existentes não está disponível.
---

# Fichas técnicas MyPan

Use somente dados oficiais devolvidos pelo MyPan. Uma ficha técnica, uma receita e um produto B2B são relacionados, mas não são o mesmo registro.

## Identificar o destino

1. Consulte `recipes` por nome ou SKU. Se o pedido mencionar produto final, consulte também `products`.
2. Uma ficha autônoma exibida em `/app/receitas` usa `kind='sub'`, inclusive quando seu tipo operacional for Produto final.
3. `kind='main'` é reservado à receita vinculada a um produto do Cardápio B2B. Não crie uma ficha `main` órfã.
4. Se houver candidatos ambíguos, apresente nome, SKU, tipo e status e peça ao usuário para escolher. Nunca duplique para contornar a ambiguidade.

## Conferir e preencher

Carregue a ficha completa com `get_mypan_record` e organize o diagnóstico nestes blocos:

- identificação: nome, SKU, subtítulo, categoria, praça, tipo e status;
- produção: rendimento primário, rendimentos secundários, unidade, peso do lote e tempo de preparo;
- composição: insumos, sub-receitas, mão de obra, quantidades, unidades e referências oficiais;
- processo: etapas em ordem, duração, equipamentos e observações;
- conservação: validade, temperatura de armazenamento e temperatura de cocção;
- segurança e custo: alergênicos, custo unitário e unidade econômica correta.

Mostre primeiro o que está completo, depois as lacunas e por fim uma proposta objetiva de preenchimento. Não invente valores ausentes. Quando o usuário fornecer dados faltantes, devolva um resumo final pronto para revisão.

## Custos e rendimentos

- `cost_unit` é o custo de uma unidade do rendimento marcado como primário; nunca assuma que é custo por kg.
- Para linha `sub`, considere o custo atual da receita referenciada e sua unidade de rendimento primário, não apenas um valor antigo da linha.
- Mão de obra só entra quando existe linha explícita `kind='labor'`.
- Sinalize como possíveis inconsistências: custo zero, ausência ou duplicidade de rendimento primário, insumo sem referência, sub-receita sem vínculo, quantidade incompatível com a unidade e ficha `main` sem produto.
- Não altere custo ou unidade automaticamente; a mudança pode afetar outras fichas e produtos.

## Criar ou revisar

- Para uma ficha nova, siga o fluxo de criação de `mypan-receitas`: consulta de duplicidade, referências oficiais, `prepare_recipe_draft`, confirmação em outro turno, criação em `draft` e leitura de verificação.
- Para uma ficha existente, as ferramentas atuais permitem consultar, conferir, gerar um plano de alteração e gerar PDF, mas não salvar edição, publicar, excluir, restaurar versão ou corrigir o registro. Informe essa limitação e entregue a lista exata de campos a alterar na página `/app/receitas/<SKU>`.
- Quando o pedido pertencer ao produto final do catálogo, encaminhe para `mypan-cardapio-b2b` em vez de criar outra receita.
- Se o usuário pedir a ficha para baixar, use `generate_recipe_pdf` com o UUID ou SKU exato e devolva o link privado recebido.

## Critério de conclusão

Em consulta, conclua somente após ler o registro oficial. Em criação, só conclua após confirmação, escrita em `draft` e nova leitura pelo SKU. Em edição, diga claramente que foi preparado um plano de alteração, não que o dado foi salvo.
