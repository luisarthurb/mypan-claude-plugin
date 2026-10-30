---
name: mypan-receitas
description: Consulta, compara, preenche e prepara a criação de receitas completas no MyPan, com insumos oficiais, sub-receitas, rendimentos, etapas, validade, temperaturas, alergênicos, equipamentos e custo. Use para localizar ou cadastrar massa, recheio, cobertura, pré-preparo ou outra ficha autônoma. A criação termina em draft; edição, publicação e exclusão de receita existente não estão disponíveis.
---

# Receitas MyPan

Trabalhe sempre com a ficha oficial da organização ativa. A memória do modelo não substitui os dados do MyPan.

## Consultar

1. Com SKU exato, use `get_mypan_record` em `recipes`.
2. Com nome parcial, use `query_mypan_resource` em `recipes`, começando com limite 5 e aumentando até 20 somente se necessário.
3. Se houver um candidato inequívoco, carregue o detalhe completo. Se houver vários, apresente nome, SKU, tipo e status e espere a escolha.
4. Ao responder, priorize identificação, rendimento primário, custo por essa unidade, ingredientes e sub-receitas, etapas, validade, temperaturas, alergênicos, equipamentos e observações.
5. Use `generate_recipe_pdf` quando o usuário pedir ficha técnica para baixar.

## Preencher uma receita nova

Reúna a ficha em blocos e pergunte somente o que estiver faltando ou ambíguo:

- identidade: nome, subtítulo, categoria, praça, tipo e observações;
- produção: rendimento principal, rendimentos secundários, unidade, peso do lote e tempo de preparo;
- composição: ao menos uma linha `ing`, `sub` ou `labor`, com quantidade e unidade;
- processo: ao menos uma etapa, com duração opcional;
- conservação e segurança: validade, temperaturas, alergênicos e equipamentos.

Toda ficha autônoma da tela Receitas usa `kind='sub'`, inclusive se `tipoCode` for Produto final. Não use `kind='main'`: ele exige vínculo com um produto B2B que esta ferramenta não cria.

## Resolver referências

- Antes de preparar, pesquise receitas por nome para evitar duplicidade.
- Para cada linha `ing`, consulte `ingredients` e use o UUID oficial em `ingredientId`. Se nenhum cadastro servir, informe a pendência e pare; não crie insumo implicitamente.
- Para cada linha `sub`, consulte `recipes`, use `refRecipeId` e mantenha a quantidade na unidade do rendimento primário atual da sub-receita.
- Não invente UUID, código de categoria, praça, tipo, unidade ou conversão. Quando houver mais de um candidato plausível, peça a escolha.
- Deve existir de um a seis rendimentos e exatamente um `isPrimary=true`. Unidades aceitas: `un`, `kg`, `L`, `cx`, `mg` e `fat`.
- Em cada rendimento, `label` é somente o nome da unidade, sem quantidade ou faixa (`discos pequenos`, nunca `8-10 discos pequenos`). Omita quando `yieldKey` já for suficiente.

## Criar com confirmação

1. Chame `prepare_recipe_draft` uma única vez, somente quando nome, `kind='sub'`, composição, rendimentos e etapas estiverem completos.
2. Mostre a prévia e peça ao usuário para enviar, sem texto adicional, a `confirmation_text` exata. Não chame a criação no mesmo turno.
3. Apenas na mensagem seguinte, depois da aprovação segura no MyPan, chame `create_recipe_draft` com o `approvalId` devolvido.
4. Consulte a receita criada com `get_mypan_record` usando o SKU devolvido.
5. Só afirme sucesso se a leitura confirmar o registro. Informe que ele está em `draft` e inclua `/app/receitas/<SKU>` para revisão humana.

## Custo e edição

- `cost_unit` é por unidade do rendimento primário, não necessariamente por kg.
- Custo de sub-receita deve refletir o custo atual da referência. Mão de obra só conta em linha `kind='labor'`.
- Para receita existente, consulte e prepare um plano campo a campo, mas não chame escrita: edição, correção, publicação, exclusão e restauração de versão ainda não estão habilitadas no chat.
- Se já existir ficha com o mesmo nome, não prepare outra versão corrigida e não ofereça excluir a anterior. Informe SKU e status e direcione a correção à ficha existente.
- Nunca diga que uma alteração foi salva quando apenas entregou o preenchimento proposto.

## Segurança

Organização, usuário e papel vêm da sessão; nunca solicite nem envie `org_id`. Somente Owner ou Manager conclui a criação. Preserve integralmente qualquer `Código técnico:` devolvido pela ferramenta.
