# Lider Studio

O site de **liderstudio.com**, a marca de criação de sites e lojas virtuais
da Lider Commerce LTDA.

Três idiomas, uma página cada:

| endereço | idioma  | arquivo          |
|----------|---------|------------------|
| `/`      | português | `index.html`     |
| `/en/`   | inglês    | `en/index.html`  |
| `/es/`   | espanhol  | `es/index.html`  |

E, na raiz, os arquivos que não são página:

| arquivo       | para que serve |
|---------------|----------------|
| `404.html`    | responde por qualquer endereço que não existe, em qualquer profundidade |
| `robots.txt`  | diz quais robôs podem entrar; os de busca estão liberados um a um |
| `llms.txt`    | o resumo que os robôs de resposta de IA leem |
| `sitemap.xml` | a lista das três páginas, cada uma apontando para as outras duas |
| `CNAME`       | o domínio próprio |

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

GitHub Pages, servindo a branch `main` deste repositório: toda alteração
publicada aqui vai ao ar sozinha, em um ou dois minutos. O DNS do domínio
fica na Cloudflare, em modo **DNS only** (nuvem cinza, não laranja): com o
proxy ligado o GitHub não consegue emitir o certificado e o endereço passa a
aparecer como não seguro.

O `CNAME` precisa continuar aqui. Ele guarda o domínio próprio; uma
publicação por cima sem ele derruba o endereço e o site volta para o
subdomínio do provedor, em silêncio.

## O que este repositório NÃO consegue fazer

O GitHub Pages serve arquivo parado. Não há redirecionamento 301 feito pelo
servidor, nem cabeçalho de cache próprio, nem processamento no servidor.
Endereço limpo (sem `.html`) só existe com pasta e `index.html` dentro, que é
como as três páginas estão montadas. É por isso que a página de erro é um
`404.html` na raiz, e não uma regra de configuração.
