Veja como simular uma notificação de pagamento em localhost. Você vai precisar de:
- Um cliente como Postman, Thunder Client ou Insomnia
- [Token Bearer](https://github.com/vsilva472/laravel-pagtesouro/wiki/Token-de-Acesso)
- Ter seguido os tutoriais [Criando um pagamento](https://github.com/vsilva472/laravel-pagtesouro/wiki/Criando-pagamentos-(exemplo-completo)) e [Retorno automático](https://github.com/vsilva472/laravel-pagtesouro/wiki/Notifica%C3%A7%C3%A3o-de-Pagamento-(Exemplo-completo))

Como aqui já programamos com o Visual Studio Code, utilizaremos a extensão [Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client)


1. Levante o servidor com:
```
php artisan serve
```

2. Abra o thunder client e configure o método para POST url para:
```php
http://localhost:8000/pagtesouro/webhook
```
Na aba `body` na guia `json` insira a resposta de pagamento:
```json
{
  "idPagamento" : "<ID DE PAGAMENTO>",
  "dataHora": "2022-05-23 12:23:00"
}
```
![image](https://user-images.githubusercontent.com/4265802/194381605-5173bd3d-336e-473b-aba1-2eb15d1cca09.png)

3. Na guia `Auth` cole seu token na aba `Bearer Token` 

![image](https://user-images.githubusercontent.com/4265802/194381897-f6aa5b90-0c0c-4d08-83a3-5773ab2ff1ab.png)

4. Clique em `SEND`. Se tiver tudo certo na aba `Response` não deve printar nada.

5. Veja no arquivo `storage/logs/laravel.log` os dados do pagamento obtido.

![image](https://user-images.githubusercontent.com/4265802/194383530-c2947046-fb26-4d9c-aab0-5f6604dd5208.png)


