1. Executando o comando para adicionar a dependência automaticamente 
```php
composer require vsilva472/laravel-pagtesouro
```

2. Baseado em uma instalação limpa abra o arquivo config/app.php navegue até a seção providers e insira no final

```php
Vsilva472\PagTesouro\Providers\PagTesouroServiceProvider::class,
```

3. Publique o arquivo de configuração
```php 
artisan vendor:publish --tag=pagtesouro
```

> A publicação do arquivo de configuração é apenas necessário caso você precise sobrescrever alguma classe de servico ou evento. As demais configurações se dão exclusivamente via variáveis de ambiente.