Neste exemplo veremos o fluxo completo e funcional de criação de pagamento partindo desde a criação do projeto laravel até a criação de um pagamento na api de homologação do PagTesouro.

1. Instalar o laravel em um terminal digite:
```
composer create-project laravel/laravel pagtesouro
```
```
cd pagtesouro
chmod 777 -R bootstrap/cache
chmod 777 -R storage
```

2. Instalar o pacote `laravel-pagtesouro`
```
composer require vsilva472/laravel-pagtesouro
```
3. Adicione o provider do pacote na sua aplicação
Abra o arquivo config/app.php navegue até a seção providers e insira no final:

```php
Vsilva472\PagTesouro\Providers\PagTesouroServiceProvider::class,
```

4. Adicionar a(s) variável(s) necessária(s) no arquivo `.env`
Edite o arquivo `.env` (se ele não existir copie o arquivo `.env.sample` para `.env`) e adicione ao final dele:
```
PAGTESOURO_TOKEN=<TOKEN BEARER AQUI>
```
Veja como conseguir o token de na [respectiva seção](https://github.com/vsilva472/laravel-pagtesouro/wiki/Token-de-Acesso)

5. Criar um arquivo de template básico em `/resources/views/layout.blade.php` com o seguinte conteúdo:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css" integrity="sha384-xOolHFLEh07PJGoPkLv1IbcEPTNtaed2xpHsD9ESMhqIYd0nLMwNLD69Npy4HI+N" crossorigin="anonymous">
    <title>PagTesouro Exemplo</title>

    @yield('css')
</head>
<body>
    @yield('content')
    @yield('js')
</body>
</html>
```
6. Criar uma request a partir a request base do pacote para  validação dos campos em `app/Http/Requests/PagamentosRequest.php`
```php
<?php

namespace App\Http\Requests;

use Vsilva472\PagTesouro\Http\Requests\PagTesouroPaymentRequest;

class PagamentosRequest extends PagTesouroPaymentRequest
{
    public function rules()
    {
        $defaults = parent::rules();
        $rules = $this->getPaymentRules();

        return $defaults + $rules;
    }

    public function getPaymentRules()
    {
        return [
            'referencia'        => 'required', // acrescente outras regras de acordo com sua necessidade
            'competencia'       => 'required|date_format:mY',
            'vencimento'        => 'required|date_format:dmY',
            'cnpjCpf'           => 'required|string', // acrescentar regras de validacao de documento
            'nomeContribuinte'  => 'required|string|min:2',
            'urlRetorno'        => 'nullable|url', // acrescentar regras para bater com a url do pagtesouro.config
            'modoNavegacao'     => 'required|in:1,2', // acrescentar regras para bater com a valor do pagtesouro.config
            'urlNotificacao'    => 'sometimes|required|url', // acrescentar regras para bater com a valor do pagtesouro.config
        ];
    }
}
```


7. Criar um controller para manipular os pagamentos
```php
php artisan make:controller PagamentoController
```
```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\PagamentoRequest;
use Illuminate\Http\Client\RequestException;
use Vsilva472\PagTesouro\Facades\PagTesouro;

class PagamentoController extends Controller
{
    public function pagar(PagamentoRequest $request) 
    {       
        try 
        {
            $resposta = PagTesouro::createPaymentIntent($request->validated());
            $pagamento  = json_decode($resposta, true);             
            $url      = PagTesouro::formatUrl($pagamento['proximaUrl']);
            // fazer algo com $pagamento para fins de demonstração estamos apenas logando
            \Log::info($pagamento); // pra gente ver o retorno em storage/logs/laravel.log

            $request->session()->flash('pagtesouro_url', $url);
            return redirect()->route('pagtesouro.pagamento');
        }

        catch (RequestException $e) 
        { 
            // Deu erro na requisicao para o pagtesouro fazer algo com exceprion
            report($e);
            return back()->with('error', $e->getMessage());
        }

        catch (\Exception $e) 
        { 
            // Erro na aplicacao fazer algo com exception
            report($e);
            return back()->with('error', $e->getMessage());
        }
    }

    /**
     * Tela de pagamento do PagTesouro
     */
    public function pagamento()
    {
        return view('pagtesouro.pagamento');
    }
}

```

8. Criar view em com form para realizar o pagamento em `resources/views/index.blade.php` e `resources/views/pagamento.blade.php` substituindo `<VALOR AQUI>` pelo seu respectivo valor
`index.blade.php`
```php
@extends('layout')

@section('content')
<form action="{{ route('pagtesouro.pagar') }}" method="POST">
    @csrf
    <div class="container">
        <div class="row">
            <div class="col-lg-8 offset-lg-2 mt-5">
                @if ($errors->any())
                <div class="alert alert-danger">
                    <ul>
                        @foreach ($errors->all() as $error)
                        <li>{{ $error }}</li>
                        @endforeach
                    </ul>
                </div>
                @endif

                @if (session()->has('error'))
                <div class="alert alert-danger">{{ session('error') }}</div>
                @endif

                <div class="card">
                    <h2 class="card-header">Inscrição de Exemplo - R$ 10,00</h2>
                    <div class="card-body">
                        <p>Esta é uma simulação de página de inscrição de curso no valor de R$ 10,00 com o mínimo de campos necessários para se criar uma intenção de pagamento com a API do PagTesouro.</p>
                        <p class="text-danger">Para este exemplo funcionar é necessário preencher os atributos "value" dos input hidden deste formulário</p>

                        <!-- Valor a ser cobrado formato: 15000.00 -->
                        <input type="hidden" name="valorPrincipal" value="10.00">

                        <!-- Deve existir no cadastro de serviços da UG e não estar excluído. SISGRU -->
                        <input type="hidden" name="codigoServico" value="<VALOR AQUI>">

                        <!-- Consultar o SISGRU (numero de referencia da unidade) -->
                        <input type="hidden" name="referencia" value="<VALOR AQUI>">

                        <!-- Formato: MMYYYY -->
                        <input type="hidden" name="competencia" value="<VALOR AQUI>">

                        <!-- Formato: DDMMYYYY -->
                        <input type="hidden" name="vencimento" value="<VALOR AQUI>">

                        <!-- Somente numeros -->
                        <input type="hidden" name="cnpjCpf" value="<VALOR AQUI>">

                        <!-- Nome da pessoa/empres que esta efetuando a "compra" -->
                        <input type="hidden" name="nomeContribuinte" value="<VALOR AQUI>">

                        <!-- Deixar vazio caso se navigation_mode = 2 (nova aba) assim ao pagar a aba se fechar sozinha ao clicar em voltar na tela do PSP de cartao de credito -->
                        <input type="hidden" name="urlRetorno" id="urlRetorno" value="{{ config('pagtesouro.return_url') }}">

                        <!-- Se o pagtesouro deve redirecionar para uma nova aba ou abrir na mesma aba a tela de pagamentos -->
                        <input type="hidden" name="modoNavegacao" id="modoNavegacao" class="form-control" value="{{ config('pagtesouro.navigation_mode') }}">

                        <!-- Para onde o pagtesouro deve enviar notificacao de alteracao de status de pagamentos -->
                        <!-- nao especifique PAGTESOURO_URL_NOTIFICACAO no .env para desativar -->
                        @if(config('pagtesouro.url.notification'))
                        <input type="text" name="urlNotificacao" class="form-control" value="{{ config('pagtesouro.url.notification') }}">
                        @endif

                        <button type="submit" class="btn btn-primary">Realizar Pagamento</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</form>
@stop
```
`pagamento.blade.php`
```php
@extends('pagtesouro.layout')

@section('css')
<style>
    .iframe-epag {
        margin: 0;
        padding: 0;
        border: 0;
        width: 1px;
        min-width: 100%;
    }
</style>
@stop

@section('content')
<div class="container">
    <div class="row">
        <div class="col-lg-12 pt-5">
            <iframe class="iframe-epag" src="{{ session('pagtesouro_url') }}" scrolling="no"></iframe>
        </div>
    </div>
</div>
@stop

@section('js')
<script src="https://cdnjs.cloudflare.com/ajax/libs/iframe-resizer/3.6.6/iframeResizer.min.js"></script>
<script>iFrameResize({ heightCalculationMethod: "documentElementOffset" }, ".iframe-epag");</script>
@stop
```

9. Criar a rota com controle no arquivo `routes/web.php`
```php
<?php

use App\Http\Controllers\PagamentoController;
use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/
Route::get('/', function () { return view('pagtesouro.index'); });
Route::post('pagtesouro', [PagamentoController::class, 'pagar'])->name('pagtesouro.pagar');
Route::get('pagtesouro/pagamento', [PagamentoController::class, 'pagamento'])->name('pagtesouro.pagamento');
```

10. Feito!! Levante o sistema com `php artisan serve` e acesse a url [http://localhost:8000](http://localhost:8000)



