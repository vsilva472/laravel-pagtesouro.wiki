Para facilitar a implementação do PagTesouro (que possui várias dependências de CSS e JS) o pacote disponibiliza um serviço sem Javascript para este fim.

Utilize o comando a seguir para publicar o arquivo na pasta `public/vendor/pagtesouro/js/pagtesouro.js`:

```php
php artisan vendor:publish --tag=pagtesouro
```

Exemplo de utilização:

```js
<script src="{{ asset('vendor/pagtesouro/js/pagtesouro.js') }}"></script>
<script>
    const PgTesouroIframe = new PagTesouroIframe();
    PgTesouroIframe.render('#pagtesouro');
</script>
```

### Modal

Se você está fazendo uso do recurso do botão "Fechar/Concliur", deve-se passar um segundo parâmetro o método `render` que é um callback.

```js
<script src="{{ asset('vendor/pagtesouro/js/pagtesouro.js') }}"></script>
<script>
    const PgTesouroIframe = new PagTesouroIframe();
    
    PgTesouroIframe
        .inSandbox()
        .render('#pagtesouro', function () {
            // botao fechar clicado.. fazer algo (fechar modal por exemplo)
        });
</script>
```


