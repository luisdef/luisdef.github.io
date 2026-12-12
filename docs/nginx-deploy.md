# Publicar com Nginx

Este site é estático: Nginx serve os arquivos diretamente, sem Node.js, PHP, banco de dados ou processo de build. Os exemplos abaixo usam Ubuntu/Debian e o domínio `luisdef.com`; ajuste o domínio e os endereços do servidor quando necessário.

## 1. Preparar DNS e servidor

Configure o registro `A` de `luisdef.com` para o IPv4 do servidor. Configure `www` como `CNAME` para `luisdef.com` (ou use um registro `A` correspondente). Se publicar um registro `AAAA`, confirme que o servidor responde corretamente por IPv6. Libere as portas TCP 80 e 443 no firewall e no provedor.

Instale Nginx e rsync:

```sh
sudo apt update
sudo apt install nginx rsync
```

Crie uma conta de deploy com acesso SSH e permissão de escrita apenas no diretório do site. Crie o diretório de publicação:

```sh
sudo install -d -o deploy -g www-data -m 0755 /var/www/luisdef.com
```

Substitua `deploy` pela conta real do servidor. Não coloque senhas, chaves privadas, tokens ou arquivos `.env` neste repositório.

Confirme a conta e as permissões no servidor antes de continuar:

```sh
id deploy
stat -c '%U:%G %a %n' /var/www/luisdef.com
```

## 2. Transferir os arquivos do site

Execute na raiz do repositório, substituindo `deploy@SERVER` pelo usuário e endereço SSH do servidor:

```sh
rsync -av -e ssh index.html robots.txt sitemap.xml deploy@SERVER:/var/www/luisdef.com/
rsync -av -e ssh en/ deploy@SERVER:/var/www/luisdef.com/en/
rsync -av -e ssh assets/ deploy@SERVER:/var/www/luisdef.com/assets/
```

Os comandos transferem somente os arquivos públicos necessários; não enviam `.git`, documentação ou arquivos de configuração local. Eles não removem arquivos existentes nem alteram o blog em `/blog`. Confira o destino antes de executar; arquivos antigos precisam ser removidos separadamente após revisão.

## 3. Configurar o virtual host

Antes de criar ou substituir qualquer configuração, inspecione o virtual host existente e faça backup. Se o blog já estiver configurado, preserve suas diretivas e integre o portfólio à configuração atual; não sobrescreva as regras de `/blog` com este exemplo. Em um servidor novo, crie `/etc/nginx/sites-available/luisdef.com`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name luisdef.com www.luisdef.com;

    root /var/www/luisdef.com;
    index index.html;
    server_tokens off;

    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;

    location = /en {
        return 301 /en/;
    }

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(?:css)$ {
        try_files $uri =404;
        expires 1d;
    }

    location ~* \.(?:png|jpe?g|webp|ico)$ {
        try_files $uri =404;
        expires 7d;
    }

    location ~* \.(?:html|xml|txt)$ {
        try_files $uri =404;
        expires -1;
    }
}
```

Ative o site e valide a configuração:

```sh
sudo ln -s /etc/nginx/sites-available/luisdef.com /etc/nginx/sites-enabled/luisdef.com
sudo nginx -t
sudo systemctl reload nginx
```

Se `sites-enabled/luisdef.com` já existir, não crie outro link; edite o arquivo existente e valide com `nginx -t` antes de recarregar.

## 4. Habilitar HTTPS

Depois que o DNS apontar para o servidor e o site responder por HTTP, instale Certbot pelo método recomendado para a distribuição e obtenha o certificado:

```sh
sudo certbot --nginx -d luisdef.com -d www.luisdef.com
sudo certbot renew --dry-run
```

Se não usar `www`, remova esse nome do DNS e do comando Certbot. Mantenha as chaves TLS e credenciais em seus locais protegidos no servidor, nunca no repositório.

## 5. Verificar e atualizar

Confirme as respostas HTTPS e o redirecionamento para a barra final do caminho inglês:

```sh
curl -I https://luisdef.com/
curl -I https://luisdef.com/en/
curl -I https://luisdef.com/en
curl -I https://luisdef.com/sitemap.xml
```

Para atualizar, repita o `rsync` da etapa 2. Para reverter, execute o mesmo comando usando os arquivos de uma revisão anterior do Git. Consulte os logs com `sudo journalctl -u nginx` ou os arquivos de log configurados pela distribuição.