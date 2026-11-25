# Lider Studio

O site de **liderstudio.com**, a marca de criação de sites e lojas virtuais
da Lider Commerce LTDA.

Três idiomas, uma página cada:

| endereço | idioma  | arquivo          |
|----------|---------|------------------|
| `/`      | português | `index.html`     |
| `/en/`   | inglês    | `en/index.html`  |
| `/es/`   | espanhol  | `es/index.html`  |

## O que tem aqui

Este repositório guarda o site **já construído**, que é o que vai para o ar:
HTML, CSS e JavaScript encolhidos, sem comentário. A raiz do repositório é a
raiz do site.

O código comentado, os geradores e os textos dos três idiomas moram no
projeto do site da Lider Commerce, em `lidercommerce-fonte.zip`. É lá que se
edita; aqui só chega o resultado. Quem editar os arquivos deste repositório
na mão vai ter o trabalho desfeito na próxima publicação.

Para gerar de novo, dentro daquele projeto:

```
python3 gerar-tudo.py
```

Isso reconstrói o site da agência e este, na mesma passada, e deixa o
resultado em `studio-publicado/`, que é o conteúdo desta raiz.

## Como vai para o ar

Cloudflare Pages, ligado a este repositório: toda alteração na branch `main`
publica sozinha.

O `CNAME` precisa continuar aqui. Ele guarda o domínio próprio; uma
publicação por cima sem ele derruba o endereço e o site volta para o
subdomínio do provedor, em silêncio.
