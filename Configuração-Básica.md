Em ordem para alterar as configurações do pacote, o arquivo de configuração deve ser publicado.

```php 
artisan vendor:publish --tag=pagtesouro
```

> A publicação do arquivo de configuração é apenas necessário caso você precise sobrescrever alguma classe de servico ou evento. As demais configurações se dão exclusivamente via variáveis de ambiente.

### Veja a lista de variáveis de ambiente que o pacote utiliza

|Variável|Descrição|
|---|---|
|PAGTESOURO_TOKEN| Bearer token de acesso a API do PagTesouro|
|PAGTESOURO_URL_PAYMENT| Url da API para criar um pagamento|
|PAGTESOURO_URL_STATUS| Url da API para consultar um pagamento|
|PAGTESOURO_URL_NOTIFICACAO| Url da sua aplicação que via receber um POST com atualiação de status pela API do PagTesouro|
|PAGTESOURO_THEME|Tema da tela de pagamentos (dark ou light)|
|PAGTESOURO_NAVIGATION_MODE|Ao confirmar um pagamento na tela do PagTesouro após ter escolhido a forma de pagamento e o Prestador de Serviços de Pagamento (PSP), este parâmetro define se a página do PSP escolhido será aberta na aba atual ou numa nova aba do navegador.|
|PAGTESOURO_RETURN_URL|URL do sistema cliente para onde o usuário será redirecionado ao selecionar a opção Concluir na tela de confirmação de pagamento do PagTesouro|

> Todas as envs da tabela acima serão detalhada nas outras páginas desta seção da wiki.
