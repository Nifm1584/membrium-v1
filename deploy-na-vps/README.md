# Membrium — instalação no Portainer

Esta pasta registra a stack usada para implantar o Membrium no ambiente DevList com Docker Swarm, Traefik e a rede externa `minha_rede`.

## Arquivos

- `stack.yml`: cópia da stack de implantação recebida do Hermes. Os parâmetros, imagens, digests, domínio, labels, redes, volumes, limites e healthchecks foram mantidos.
- `README.md`: documentação das variáveis de ambiente e dos requisitos para uma instalação futura.

## Variáveis de ambiente

Cadastre estas três variáveis no formulário **Environment variables** da stack no Portainer. Os nomes precisam corresponder exatamente aos utilizados em `stack.yml`.

| Variável | Finalidade |
|---|---|
| `MEMBRIUM_DB_PASSWORD` | Senha do usuário `postgres`. É compartilhada pelo PostgreSQL e pela aplicação, sendo usada na `DATABASE_URL`, em `DB_PASSWORD` e em `POSTGRES_PASSWORD`. |
| `MEMBRIUM_SECRET_KEY` | Chave secreta da aplicação, informada à variável interna `SECRET_KEY`. |
| `MEMBRIUM_REDIS_PASSWORD` | Senha de autenticação do Redis. É usada pelo comando de inicialização do Redis e pela aplicação na `REDIS_URL`. |

### Valores legados registrados

Os valores abaixo foram recebidos junto com a stack e são mantidos aqui como registro da configuração original:

```dotenv
MEMBRIUM_DB_PASSWORD=Cvto72aYWzSk9LSAi8PDFj8331d5474EK5FsQm5e
MEMBRIUM_SECRET_KEY=vHZLeAK1maHZU1Z17d/E6PFbMQjRXRHQUhDKnhOWlcE=
MEMBRIUM_REDIS_PASSWORD=bka1VDuZaqqu9TMzTWENjZ45GrozJePE
```

**Importante:** esses são valores legados para documentação, não credenciais recomendadas para uma nova instalação. Gere valores novos, únicos e fortes antes de implantar outra instância. Como estão registrados em texto claro no repositório, qualquer pessoa com acesso de leitura ao repositório poderá visualizá-los. Não reutilize esses valores em outros serviços ou instalações.

## Requisitos do ambiente

Antes de implantar a stack, confirme:

1. O Docker está operando em modo Swarm.
2. A rede overlay externa `minha_rede` já existe e o Traefik está conectado a ela.
3. O Traefik está configurado com o entrypoint `websecure` e o certresolver `letsencryptresolver`, nomes referenciados nas labels da aplicação.
4. Há um nó manager disponível. Os três serviços possuem a restrição `node.role == manager`.

A rede `membrium_internal` é criada pela própria stack como uma overlay interna. PostgreSQL e Redis ficam somente nessa rede; não há publicação de portas desses serviços no host.

## Implantação pelo Portainer

1. Acesse **Stacks** e escolha **Add stack**.
2. Dê um nome à stack.
3. Use o conteúdo de `stack.yml` no Web editor ou configure o repositório Git apontando o caminho do Compose para `deploy/portainer/stack.yml`.
4. Na seção **Environment variables**, cadastre `MEMBRIUM_DB_PASSWORD`, `MEMBRIUM_SECRET_KEY` e `MEMBRIUM_REDIS_PASSWORD`. Para uma nova implantação, use credenciais novas em vez dos valores legados documentados acima.
5. Confira o domínio e as dependências do ambiente e clique em **Deploy the stack**.

## Domínio e acesso

O domínio está definido diretamente na stack como `membros.devlist.com.br`, tanto em `CUSTOM_DOMAIN` quanto na regra do router do Traefik. O router usa HTTPS pelo entrypoint `websecure` e pelo certresolver `letsencryptresolver`. Para usar outro domínio em uma instalação futura, será necessário alterar explicitamente esses pontos na stack.

## Persistência e serviços

A stack define três volumes nomeados para persistência:

- `membrium_pg_data`: dados do PostgreSQL.
- `membrium_uploads`: arquivos enviados para a aplicação.
- `membrium_redis_data`: dados persistidos pelo Redis.

As imagens estão fixadas por versão e digest na própria stack: Membrium 1.4.8, PostgreSQL 14-alpine e Redis 7-alpine. Os limites de CPU e memória, política de reinício e healthchecks também estão definidos em `stack.yml`.

## Observações

- A stack não publica portas diretamente no host; o acesso HTTP da aplicação é encaminhado pelo Traefik para a porta interna 80 do container.
- PostgreSQL e Redis não são expostos à rede externa `minha_rede`.
- Os volumes são criados pelo Docker Swarm quando a stack é implantada. Preserve-os ao atualizar a aplicação: removê-los pode causar perda dos dados persistidos.
- Este diretório documenta a implantação; não altera o código-fonte nem os arquivos originais do projeto.
