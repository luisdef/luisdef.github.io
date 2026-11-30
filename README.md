# luisdef.com

Portfólio pessoal estático, disponível em português e inglês.

## Estrutura

- `index.html`: página em português (`pt-BR`).
- `en/index.html`: página em inglês.
- `assets/`: estilos, imagens e favicon locais.
- `robots.txt` e `sitemap.xml`: instruções de rastreamento e URLs indexáveis.
- `docs/nginx-deploy.md`: guia para publicar em um servidor Nginx.

O site não usa dependências de runtime, fontes remotas ou build step.

## Preview local

Na raiz do repositório, execute:

```sh
python3 -m http.server 8000
```

Abra `http://localhost:8000/` ou `http://localhost:8000/en/`.

## Publicação

O domínio `luisdef.com` é declarado em `CNAME`. Para GitHub Pages, configure a fonte de publicação como a branch `main`, diretório `/ (root)`, e configure os registros DNS do domínio. O guia alternativo para Nginx está em [docs/nginx-deploy.md](docs/nginx-deploy.md).
