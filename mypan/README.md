# MyPan para o Claude

Conecte o Claude ao [MyPan](https://www.mypan.com.br), o sistema de gestão
para padarias e restaurantes, e consulte ou cadastre dados da sua empresa
numa conversa: estoque e insumos abaixo do mínimo, vendas por loja e forma
de pagamento, receitas, fichas técnicas e cardápios B2B e B2C.

## O que vem no plugin

- **Conector MyPan**: acesso à sua conta MyPan, com login próprio do MyPan.
- **mypan-regras**: só responde com dados do MyPan, não duplica cadastro e
  nunca grava sem a sua aprovação.
- **mypan-receitas** e **mypan-fichas-tecnicas**: consultar, conferir e
  preparar receitas e fichas técnicas.
- **mypan-cardapio-b2b** e **mypan-cardapio-b2c**: montar e revisar produtos
  de produção, atacado e venda ao consumidor.

## Como usar

1. Adicione o plugin em **Personalizar → Plugins**.
2. Abra o plugin, vá em **Conectores** e conecte o MyPan. Entre com seu
   e-mail e senha do MyPan e escolha a empresa.
3. Peça em português, por exemplo: "quais insumos estão abaixo do mínimo?"
   ou "cadastra a receita de brioche com os insumos que já existem".

Toda criação ou alteração é preparada na conversa e só é gravada depois que
você aprova: na página segura do MyPan ou, se você marcar essa opção ao
conectar, com um sim na própria conversa.

No Claude Code:

```bash
/plugin install mypan --marketplace luisarthurb/mypan-claude-plugin
```

## Dados

O plugin envia ao MyPan apenas as consultas e os cadastros que você pede,
pelo conector em `csozsmftrmaqpygoarsl.supabase.co`, servidor do MyPan. O
acesso fica limitado à empresa que você autorizou no login. O plugin não
guarda dados e não envia nada a outros serviços.

Privacidade: https://www.mypan.com.br/privacidade ·
Termos: https://www.mypan.com.br/termos ·
Suporte: https://www.mypan.com.br/suporte
