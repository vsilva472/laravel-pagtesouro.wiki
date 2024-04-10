A primeira e talvez a única coisa que você precise configurar no pacote seja o token de acesso.

- `'token' => env('PAGTESOURO_TOKEN'),`

Este token é gerado pelo SISGRU de sua unidade.  
Veja como obter o token de homoloção [aqui](https://pagtesouro.tesouro.gov.br/docs/orgao)

> Existe diferenciação de ambiente, ou seja, você precisará de um token do ambiente de homoloção e outro para o ambiente de produção do SISGRU

|Ambiente SISGRU|Url|
|---|---|
|Homologação|https://homsisgru.tesouro.gov.br/sisgru/public/pages/login.jsf|
|Produção|https://www.sisgru.tesouro.gov.br/|

## Obtendo o token
Clique na imagem abaixo para assistir o vídeo ilustrativo de como obter o token de acesso para API do PagTesouro

[![Obter o token de acesso](https://img.youtube.com/vi/cpDMQsMiFTw/0.jpg)](https://www.youtube.com/watch?v=cpDMQsMiFTw)

## Mais informações
O Tesouro nacional lançou um playlist no youtube sobre PagTesouro e SisGRU. [Clique aqui](https://www.youtube.com/watch?v=paMdmPYvzQ0&list=PLJDqJWGmL7kYQ3G-KwRJpD7QHf5UTRPEk) para visitar
