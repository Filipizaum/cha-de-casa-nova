# Nosso 1 aninho de casamento
Felipe e Keity


Site estático (GitHub Pages), sem banco de dados. Tudo é editado em `lista.json`.

## Publicar (uma vez)
Settings → Pages → Source: "Deploy from a branch" → `main` e `/ (root)` → Save.

## Gerenciar os itens
Abra `lista.json` no GitHub, clique no lápis, edite e faça o commit. O site atualiza em poucos minutos.

- **Novo item:** copie uma linha de item. Separe os itens com vírgula, sem vírgula depois do último.
- **Alguém comprou:** aumente `comprados`. Quando chegar em `quantidade`, aparece "Já presenteado".
- **Foto:** envie a imagem para a pasta `fotos/` e informe o caminho em `imagem`.
- **WhatsApp:** preencha `whatsapp` com DDI e DDD, só números. Sem isso, o botão não aparece.
- **Link da loja:** endereço completo, começando com `https://`.

Atenção: o repositório e o site são públicos. Não coloque endereço nem outros dados pessoais que não queira expor.
