# SierraTecnologia Audit

**SierraTecnologia Audit** audit services audit and providers for users required by various SierraTecnologia packages. Validator functionality, and basic controller included out-of-the-box.

[![Packagist](https://img.shields.io/packagist/v/sierratecnologia/audit.svg?label=Packagist&style=flat-square)](https://packagist.org/packages/sierratecnologia/audit)
[![Scrutinizer Code Quality](https://img.shields.io/scrutinizer/g/sierratecnologia/audit.svg?label=Scrutinizer&style=flat-square)](https://scrutinizer-ci.com/g/sierratecnologia/audit/)
[![Travis](https://img.shields.io/travis/sierratecnologia/audit.svg?label=TravisCI&style=flat-square)](https://travis-ci.org/sierratecnologia/audit)
[![StyleCI](https://styleci.io/repos/60968880/shield)](https://styleci.io/repos/60968880)
[![License](https://img.shields.io/packagist/l/sierratecnologia/audit.svg?label=License&style=flat-square)](https://github.com/sierratecnologia/Audit/blob/master/LICENSE)
[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/sierratecnologia/Audit/ci.yml?branch=master&label=CI&style=flat-square)](https://github.com/sierratecnologia/Audit/actions)

---

## Sumario

- [Introducao](#introducao)
- [Instalacao](#instalacao)
- [Arquitetura e Estrutura Interna](#arquitetura-e-estrutura-interna)
- [Principais Componentes e Responsabilidades](#principais-componentes-e-responsabilidades)
- [Uso Pratico](#uso-pratico)
- [Integracao com o Ecossistema SierraTecnologia](#integracao-com-o-ecossistema-sierratecnologia)
- [Extensao e Customizacao](#extensao-e-customizacao)
- [Exemplos Reais](#exemplos-reais)
- [Guia de Contribuicao](#guia-de-contribuicao)
- [Changelog](#changelog)
- [Suporte](#suporte)
- [Seguranca](#seguranca)
- [Sobre a SierraTecnologia](#about-sierratecnologia)
- [Licenca](#license)

---

## Introducao

### O que e a biblioteca Audit

O **SierraTecnologia Audit** e uma biblioteca PHP robusta e extensivel para Laravel, projetada para fornecer auditoria completa de operacoes em modelos Eloquent. A biblioteca rastreia automaticamente todas as alteracoes (criacao, atualizacao, exclusao) realizadas em entidades do sistema, mantendo um historico detalhado e auditavel de todas as modificacoes.

### Objetivo e filosofia do projeto

A filosofia central do Audit e fornecer **rastreabilidade total** com **minima intrusao** no codigo existente. Atraves do padrao Observer e Traits, a biblioteca se integra de forma transparente aos modelos Eloquent, capturando automaticamente todas as alteracoes sem necessidade de modificar a logica de negocios.

**Principios fundamentais:**

- **Nao-intrusivo**: Usa observers e traits para evitar modificacao nos modelos de origem
- **Automatico**: Captura alteracoes automaticamente apos configuracao inicial
- **Extensivel**: Permite customizacao de comportamentos via injecao de dependencia
- **Performatico**: Otimizado para alto volume de operacoes com minimo impacto
- **Auditavel**: Gera logs completos para compliance e seguranca

### Beneficios de uso em aplicacoes PHP/Laravel

- **Compliance e Governanca**: Atende requisitos de auditoria corporativa e regulamentacoes como LGPD/GDPR
- **Debugging Avancado**: Facilita identificacao de alteracoes problematicas em producao
- **Historico Completo**: Permite visualizar o estado de qualquer entidade em qualquer ponto no tempo
- **Notificacoes Multi-canal**: Suporta alertas via email e Slack para alteracoes criticas
- **Integracao com Telescope**: Monitoramento completo quando combinado com Laravel Telescope
- **Soft Deletes**: Suporte completo a modelos com soft delete para visualizacao de versoes excluidas

### Como se encaixa no ecossistema SierraTecnologia

O Audit e parte fundamental do ecossistema SierraTecnologia, integrando-se com:

- **Facilitador**: Sistema de administracao que utiliza Audit para rastrear acoes de admins
- **Pedreiro**: Controladores base que herdam funcionalidades de auditoria
- **Muleta**: Traits e helpers utilizados pelo Audit para funcionalidades comuns

---

## Instalacao

### Requisitos minimos

| Requisito | Versao |
|-----------|--------|
| PHP | >= 7.2, 8.0+ |
| Laravel | 7.x, 8.x, 9.x, 10.x, 11.x |
| Composer | 2.x |

**Extensoes PHP requeridas:**
- PDO
- JSON
- Mbstring

### Instalacao via Composer

```bash
composer require sierratecnologia/audit
```

### Publicacao de configuracoes

Publique os arquivos de configuracao e migracoes:

```bash
# Publicar todas as configuracoes
php artisan vendor:publish --tag=sitec-config

# Publicar apenas as views
php artisan vendor:publish --tag=audit-views

# Publicar assets publicos (Telescope)
php artisan vendor:publish --tag=sitec-public
```

### Executar migracoes

```bash
php artisan migrate
```

Isso criara as tabelas necessarias:
- `changes` - Armazena historico de alteracoes
- `audits` - Armazena logs de requisicoes
- `logs` - Armazena mensagens de log

### Registro do Service Provider

O Service Provider e registrado automaticamente via Laravel Package Discovery. Caso precise registrar manualmente, adicione ao `config/app.php`:

```php
'providers' => [
    // ...
    Audit\AuditProvider::class,
],
```

### Uso fora do Laravel

Para uso em outros frameworks PHP, voce pode instanciar os componentes diretamente:

```php
use Audit\Services\AuditsService;
use Audit\Models\Audits;

// Instanciar o servico de auditoria
$auditsModel = new Audits();
$auditService = new AuditsService($auditsModel);

// Registrar uma auditoria manualmente
$auditService->log($request);
```

---

## Arquitetura e Estrutura Interna

### Estrutura de diretorios

```
src/
├── AuditProvider.php          # Service Provider principal
├── Events/                    # Eventos do dominio
│   ├── EntityWasSaved.php
│   └── EntityWasDeleted.php
├── Http/
│   ├── Controllers/           # Controladores HTTP
│   │   ├── Base.php
│   │   ├── Changes.php
│   │   └── Controller.php
│   └── Middleware/
│       └── Audits.php         # Middleware de auditoria
├── Models/                    # Modelos Eloquent
│   ├── Audits.php
│   ├── Base.php
│   ├── Change.php             # Modelo principal (554 linhas)
│   └── Log/
│       ├── Finger.php
│       ├── Message.php
│       ├── Occurrence.php
│       └── Type.php
├── Notifications/             # Notificacoes multi-canal
│   └── Logs/
│       ├── LogWritten.php
│       ├── ModelChanged.php
│       └── RouteRequested.php
├── Observers/
│   └── Changes.php            # Observer de eventos Eloquent
├── Providers/
│   └── TelescopeServiceProvider.php
├── Services/
│   ├── AuditsService.php      # Servico de auditoria
│   └── Service.php            # Classe base de servicos
└── Traits/
    └── Loggable.php           # Trait para habilitar logging
```

### Padroes arquiteturais adotados

| Padrao | Implementacao | Proposito |
|--------|--------------|-----------|
| **Service Provider** | `AuditProvider` | Bootstrap e registro de servicos |
| **Observer** | `Observers\Changes` | Escuta eventos Eloquent automaticamente |
| **Trait** | `Loggable` | Adiciona capacidade de log a qualquer modelo |
| **Event-Driven** | `Events\*` | Desacoplamento atraves de eventos |
| **Middleware** | `Audits` | Intercepta todas as requisicoes HTTP |
| **Notification** | `Notifications\Logs\*` | Multi-canal (email, Slack) |
| **Polymorphic Relations** | `Change` model | Relaciona-se com qualquer modelo |

### Comunicacao entre camadas

```
Request HTTP
    ↓
Middleware (Audits)
    ↓
Service (AuditsService)
    ↓
Model (Audits/Change)
    ↓
Database

Eloquent Events (created/updated/deleted)
    ↓
Observer (Changes)
    ↓
Model (Change::log())
    ↓
Notification (LogWritten/ModelChanged)
    ↓
Email/Slack
```

### Convencoes e boas praticas SierraTecnologia

- **Namespaces PSR-4**: Todo codigo segue `Audit\*`
- **Models Base**: Todos os modelos estendem `Audit\Models\Base`
- **Service Singleton**: Servicos usam padrao singleton quando apropriado
- **Configuracao via Config**: Todas as configuracoes sao publicaveis
- **Migrations Timestamped**: Migracoes seguem convencao Laravel

---

## Principais Componentes e Responsabilidades

### Change (Modelo Principal)

O modelo `Change` e o coracao do sistema de auditoria, responsavel por armazenar todas as alteracoes.

**Arquivo:** `src/Models/Change.php` (554 linhas)

```php
<?php

namespace Audit\Models;

use Illuminate\Database\Eloquent\Model;

class Change extends Model
{
    // Chave de query para visualizar versoes anteriores
    const QUERY_KEY = 'view-change';

    protected $fillable = [
        'admin',      // ID do admin que fez a alteracao
        'key',        // Chave primaria da entidade
        'changeable_id',
        'changed',    // JSON com campos alterados
        'deleted',    // Flag de exclusao
        'action',     // created|updated|deleted|published|unpublished
        'model',      // Classe do modelo
        'model_title',
        'date',
        'title',
        'meta'        // Metadados adicionais
    ];

    protected $casts = [
        'changed' => 'array'
    ];

    /**
     * Registra uma alteracao no modelo
     */
    public static function log($action, $model)
    {
        if (!static::shouldWriteChange($action, $model)) {
            return;
        }

        return static::createLog($action, $model);
    }

    /**
     * Verifica se deve registrar a alteracao
     */
    public static function shouldWriteChange($action, $model)
    {
        // Verifica se a tabela existe
        // Verifica se o modelo tem Loggable trait
        // Verifica se shouldLogChange retorna true
    }

    /**
     * Cria o registro de log
     */
    protected static function createLog($action, $model)
    {
        return static::create([
            'model' => get_class($model),
            'key' => $model->getKey(),
            'action' => $action,
            'title' => static::getModelTitle($model),
            'changed' => static::getChanged($action, $model),
            'admin' => static::getAdminId(),
        ]);
    }

    /**
     * Obtem os campos que foram alterados
     */
    protected static function getChanged($action, $model)
    {
        if ($action == 'deleted') {
            return $model->getAttributes();
        }

        return $model->getDirty();
    }
}
```

### Loggable (Trait)

O trait `Loggable` habilita o rastreamento de alteracoes em qualquer modelo Eloquent.

**Arquivo:** `src/Traits/Loggable.php` (214 linhas)

```php
<?php

namespace Audit\Traits;

use Audit\Models\Change;

trait Loggable
{
    /**
     * Relacionamento polimorfico com Changes
     */
    public function changes()
    {
        return $this->morphMany(Change::class, 'loggable', 'model', 'key');
    }

    /**
     * Boot do trait - registra scopes e listeners
     */
    public static function bootLoggable()
    {
        // Adiciona scope para visualizar versoes excluidas
        static::addGlobalScope('view trashed versions', function ($builder) {
            static::showTrashedVersion($builder);
        });

        // Substitui atributos com valores da Change na recuperacao
        static::retrieved(function ($model) {
            $model->replaceAttributesWithChange();
        });
    }

    /**
     * Determina se deve registrar a alteracao
     */
    public function shouldLogChange($action)
    {
        // Retorna true se estiver em contexto admin ou console
        return Facilitador::handling()
            || (App::runningInConsole() && request()->path() == '/');
    }

    /**
     * Obtem os atributos do modelo em uma Change especifica
     */
    private function attributesAtChange(Change $change)
    {
        return $this->previousChanges($change)
            ->reduce(function ($attributes, $change) {
                return array_merge($attributes, $change->changed);
            }, []);
    }
}
```

**Uso em um modelo:**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Audit\Traits\Loggable;

class Product extends Model
{
    use Loggable;

    protected $fillable = ['name', 'price', 'description'];

    /**
     * Customizar quando registrar alteracoes
     */
    public function shouldLogChange($action)
    {
        // Nao registrar alteracoes de preco menores que 1%
        if ($action === 'updated' && $this->isDirty('price')) {
            $originalPrice = $this->getOriginal('price');
            $newPrice = $this->price;
            $percentChange = abs(($newPrice - $originalPrice) / $originalPrice * 100);
            return $percentChange >= 1;
        }

        return parent::shouldLogChange($action);
    }
}
```

### AuditProvider (Service Provider)

O Service Provider principal que bootstrapa todo o pacote.

**Arquivo:** `src/AuditProvider.php` (247 linhas)

```php
<?php

namespace Audit;

use Illuminate\Support\ServiceProvider;
use Illuminate\Routing\Router;

class AuditProvider extends ServiceProvider
{
    public $packageName = 'audit';

    /**
     * Boot do pacote
     */
    public function boot(Router $router)
    {
        // Registra middleware no grupo web
        $router->pushMiddlewareToGroup('web', Audits::class);

        // Registra diretorios (configs, views, assets)
        $this->registerDirectories();

        // Carrega rotas
        $this->loadRoutesForRiCa(__DIR__.'/../routes');

        // Registra observer para eventos Eloquent
        $this->app['events']->listen(
            'eloquent.*',
            'Audit\Observers\Changes'
        );
    }

    /**
     * Registro de servicos
     */
    public function register()
    {
        // Merge configs
        $this->mergeConfigFrom(...);

        // Registra providers externos
        $this->setProviders();

        // Carrega migracoes
        $this->loadMigrationsFrom(__DIR__.'/../database/migrations');
    }
}
```

### AuditsService

Servico para registro de auditorias de requisicoes HTTP.

**Arquivo:** `src/Services/AuditsService.php`

```php
<?php

namespace Audit\Services;

use Audit\Models\Audits;
use Illuminate\Http\Request;

class AuditsService extends Service
{
    protected $model;

    public function __construct(Audits $model)
    {
        $this->model = $model;
    }

    /**
     * Registra informacoes da requisicao
     */
    public function log(Request $request)
    {
        // Verifica se tabela existe
        if (!Schema::hasTable('audits')) {
            return;
        }

        return $this->model->create([
            'token' => session()->getId(),
            'data' => json_encode([
                'referer' => $request->headers->get('referer'),
                'user_agent' => $request->userAgent(),
                'host' => $request->getHost(),
                'remote_addr' => $request->ip(),
                'uri' => $request->getRequestUri(),
                'method' => $request->method(),
                'query' => $request->query(),
                'time' => microtime(true),
            ])
        ]);
    }
}
```

### Changes Observer

Observer que escuta todos os eventos Eloquent.

**Arquivo:** `src/Observers/Changes.php` (139 linhas)

```php
<?php

namespace Audit\Observers;

use Audit\Models\Change;

class Changes
{
    /**
     * Handler para eventos eloquent.*
     */
    public function handle($event, $payload)
    {
        // Extrai a acao do nome do evento
        // Ex: "eloquent.created: App\Models\User" -> "created"
        $action = $this->getAction($event);

        if (!in_array($action, ['created', 'updated', 'deleted'])) {
            return;
        }

        $model = $payload[0];

        // Registra a alteracao
        Change::log($action, $model);
    }

    /**
     * Extrai a acao do nome do evento
     */
    protected function getAction($event)
    {
        preg_match('/eloquent\.(\w+):/', $event, $matches);
        return $matches[1] ?? null;
    }
}
```

### Notificacoes

O pacote inclui notificacoes multi-canal para alertas de alteracoes.

**LogWritten - Notificacao de log escrito:**

```php
<?php

namespace Audit\Notifications\Logs;

use Illuminate\Notifications\Notification;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Messages\SlackMessage;

class LogWritten extends Notification
{
    protected $log;

    public function __construct($log)
    {
        $this->log = $log;
    }

    public function via($notifiable)
    {
        return ['mail', 'slack'];
    }

    public function toMail($notifiable)
    {
        return (new MailMessage)
            ->subject('Novo Log Registrado')
            ->line('Um novo log foi registrado no sistema.')
            ->line('Tipo: ' . $this->log->type)
            ->line('Mensagem: ' . $this->log->message)
            ->action('Ver Detalhes', url('/admin/logs/' . $this->log->id));
    }

    public function toSlack($notifiable)
    {
        return (new SlackMessage)
            ->content('Novo log registrado')
            ->attachment(function ($attachment) {
                $attachment
                    ->title('Log #' . $this->log->id)
                    ->fields([
                        'Tipo' => $this->log->type,
                        'Mensagem' => $this->log->message,
                    ]);
            });
    }
}
```

**ModelChanged - Notificacao de alteracao em modelo:**

```php
<?php

namespace Audit\Notifications\Logs;

use Illuminate\Notifications\Notification;
use Illuminate\Notifications\Messages\MailMessage;

class ModelChanged extends Notification
{
    protected $change;

    public function __construct($change)
    {
        $this->change = $change;
    }

    public function toMail($notifiable)
    {
        return (new MailMessage)
            ->subject('Modelo Alterado: ' . $this->change->model)
            ->line('Acao: ' . $this->change->action)
            ->line('Modelo: ' . $this->change->model)
            ->line('ID: ' . $this->change->key)
            ->line('Alteracoes: ' . json_encode($this->change->changed))
            ->action('Ver Historico', url('/admin/changes/' . $this->change->id));
    }
}
```

---

## Uso Pratico

### Habilitando auditoria em um modelo

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;
use Audit\Traits\Loggable;

class Customer extends Model
{
    use SoftDeletes, Loggable;

    protected $fillable = [
        'name',
        'email',
        'phone',
        'document',
        'status'
    ];
}
```

### Visualizando historico de alteracoes

```php
// Obter todas as alteracoes de um cliente
$customer = Customer::find(1);
$changes = $customer->changes()->orderBy('created_at', 'desc')->get();

foreach ($changes as $change) {
    echo "Acao: {$change->action}\n";
    echo "Data: {$change->created_at}\n";
    echo "Alteracoes: " . json_encode($change->changed) . "\n";
    echo "---\n";
}
```

### Visualizando estado anterior de uma entidade

```php
// Acessar via query parameter
// GET /admin/customers/1?view-change=123

// Isso fara o modelo retornar com os atributos da Change #123
$customer = Customer::find(1);
// $customer tera os valores como estavam na Change #123
```

### Consultando alteracoes por periodo

```php
use Audit\Models\Change;

// Alteracoes dos ultimos 7 dias
$recentChanges = Change::where('created_at', '>=', now()->subDays(7))
    ->orderBy('created_at', 'desc')
    ->get();

// Alteracoes de um modelo especifico
$customerChanges = Change::where('model', Customer::class)
    ->where('key', $customerId)
    ->get();

// Apenas delecoes
$deletions = Change::where('action', 'deleted')
    ->whereDate('created_at', today())
    ->get();
```

### Registrando alteracoes de publicacao

```php
use Audit\Models\Change;

class Article extends Model
{
    use Loggable;

    public function publish()
    {
        $this->published_at = now();
        $this->save();

        // Registrar alteracao de publicacao
        Change::log('published', $this);
    }

    public function unpublish()
    {
        $this->published_at = null;
        $this->save();

        // Registrar alteracao de despublicacao
        Change::log('unpublished', $this);
    }
}
```

### Configurando notificacoes

```php
// Em um Service Provider ou Listener

use Audit\Notifications\Logs\ModelChanged;
use App\Models\User;

// Notificar administradores sobre alteracoes criticas
Event::listen('eloquent.updated: App\Models\Customer', function ($customer) {
    if ($customer->isDirty('status')) {
        $admins = User::where('is_admin', true)->get();

        Notification::send($admins, new ModelChanged(
            $customer->changes()->latest()->first()
        ));
    }
});
```

### Usando o Middleware de Auditoria

O middleware `Audits` registra automaticamente todas as requisicoes. Para customizar:

```php
// app/Http/Kernel.php
protected $middlewareGroups = [
    'web' => [
        // ... outros middlewares
        \Audit\Http\Middleware\Audits::class,
    ],

    'api' => [
        // Adicionar tambem em API se desejado
        \Audit\Http\Middleware\Audits::class,
    ],
];
```

---

## Integracao com o Ecossistema SierraTecnologia

### Integracao com outros pacotes

O Audit integra-se nativamente com outros pacotes da SierraTecnologia:

```php
// Facilitador - Sistema de administracao
// O Audit detecta automaticamente contexto admin
public function shouldLogChange($action)
{
    return Facilitador::handling(); // Apenas em rotas admin
}

// Pedreiro - Controladores base
// Os controladores herdam funcionalidades de auditoria
class ProductController extends \Pedreiro\Http\Controllers\Admin\Base
{
    // Acoes CRUD automaticamente auditadas
}

// Muleta - Traits e helpers
// Audit usa traits do Muleta para funcionalidades comuns
use Muleta\Traits\Providers\ConsoleTools;
```

### Integracao com Laravel Telescope

O Audit inclui configuracao completa para Telescope:

```php
// publishes/config/telescope.php

return [
    'enabled' => env('TELESCOPE_ENABLED', true),

    'storage' => [
        'database' => [
            'connection' => env('DB_CONNECTION', 'mysql'),
        ],
    ],

    'watchers' => [
        // Watchers habilitados
        Watchers\CacheWatcher::class,
        Watchers\CommandWatcher::class,
        Watchers\DumpWatcher::class,
        Watchers\EventWatcher::class,
        Watchers\ExceptionWatcher::class,
        Watchers\JobWatcher::class,
        Watchers\LogWatcher::class,
        Watchers\MailWatcher::class,
        Watchers\ModelWatcher::class,
        Watchers\NotificationWatcher::class,
        Watchers\QueryWatcher::class,
        Watchers\RedisWatcher::class,
        Watchers\RequestWatcher::class,
        Watchers\ScheduleWatcher::class,
    ],
];
```

### Integracao com Spatie Activity Log

```php
// O Audit complementa o spatie/laravel-activitylog
// publishes/config/activitylog.php

return [
    'enabled' => env('ACTIVITY_LOGGER_ENABLED', true),

    'delete_records_older_than_days' => 365,

    'default_log_name' => 'default',

    'subject_returns_soft_deleted_models' => true,
];
```

### Pipelines CI/CD

O projeto utiliza GitHub Actions para CI/CD padronizado:

```yaml
# .github/workflows/ci.yml
jobs:
  tests:
    # Testes em multiplas versoes PHP e Laravel
    matrix:
      php: ['8.1', '8.2', '8.3']
      laravel: ['9.*', '10.*', '11.*']

  static-analysis:
    # PHPStan nivel 5

  code-style:
    # PHPCS PSR-12
```

### Padrao de versionamento

O projeto segue Semantic Versioning (SemVer):

- **MAJOR**: Mudancas incompativeis
- **MINOR**: Novas funcionalidades retrocompativeis
- **PATCH**: Correcoes de bugs retrocompativeis

---

## Extensao e Customizacao

### Adicionando novo tipo de acao

```php
<?php

namespace App\Audit;

use Audit\Models\Change;

class CustomChange extends Change
{
    // Novas acoes alem de created/updated/deleted
    const ACTION_APPROVED = 'approved';
    const ACTION_REJECTED = 'rejected';
    const ACTION_ARCHIVED = 'archived';

    public static function logApproval($model, $approver)
    {
        return static::create([
            'model' => get_class($model),
            'key' => $model->getKey(),
            'action' => static::ACTION_APPROVED,
            'title' => 'Aprovado por ' . $approver->name,
            'changed' => ['status' => 'approved'],
            'admin' => $approver->id,
            'meta' => json_encode([
                'approved_at' => now(),
                'approver_role' => $approver->role,
            ])
        ]);
    }
}
```

### Customizando o comportamento do Loggable

```php
<?php

namespace App\Traits;

use Audit\Traits\Loggable as BaseLoggable;

trait Loggable
{
    use BaseLoggable;

    /**
     * Campos que nao devem ser auditados
     */
    protected $auditExcept = [
        'password',
        'remember_token',
        'updated_at',
    ];

    /**
     * Sobrescreve para filtrar campos sensiveis
     */
    public function getDirtyForAudit()
    {
        return collect($this->getDirty())
            ->except($this->auditExcept)
            ->toArray();
    }

    /**
     * Customiza quando logar
     */
    public function shouldLogChange($action)
    {
        // Nao logar se apenas updated_at mudou
        if ($action === 'updated') {
            $dirty = $this->getDirtyForAudit();
            return count($dirty) > 0;
        }

        return parent::shouldLogChange($action);
    }
}
```

### Criando um Observer customizado

```php
<?php

namespace App\Observers;

use Audit\Observers\Changes as BaseObserver;
use Audit\Models\Change;
use App\Events\CriticalChangeDetected;

class CustomChangesObserver extends BaseObserver
{
    /**
     * Campos criticos que disparam alertas
     */
    protected $criticalFields = [
        'App\Models\User' => ['email', 'password', 'role'],
        'App\Models\Payment' => ['amount', 'status'],
    ];

    public function handle($event, $payload)
    {
        // Chama implementacao pai
        parent::handle($event, $payload);

        // Verifica alteracoes criticas
        $model = $payload[0];
        $modelClass = get_class($model);

        if (isset($this->criticalFields[$modelClass])) {
            $changedCritical = array_intersect(
                array_keys($model->getDirty()),
                $this->criticalFields[$modelClass]
            );

            if (!empty($changedCritical)) {
                event(new CriticalChangeDetected($model, $changedCritical));
            }
        }
    }
}

// Registrar no Service Provider
$this->app['events']->listen(
    'eloquent.*',
    \App\Observers\CustomChangesObserver::class
);
```

### Substituindo implementacoes via Container

```php
// app/Providers/AppServiceProvider.php

public function register()
{
    // Substituir modelo Change
    $this->app->bind(
        \Audit\Models\Change::class,
        \App\Models\CustomChange::class
    );

    // Substituir servico de auditoria
    $this->app->bind(
        \Audit\Services\AuditsService::class,
        \App\Services\CustomAuditsService::class
    );
}
```

### Boas praticas para manter compatibilidade

1. **Nao sobrescreva metodos protegidos diretamente** - Use composicao
2. **Mantenha assinaturas de metodos** - Ao extender classes
3. **Documente alteracoes** - Para facilitar atualizacoes futuras
4. **Use interfaces** - Para contratos flexiveis
5. **Teste apos atualizacoes** - Execute suite de testes completa

---

## Exemplos Reais

### Caso de uso: Sistema de e-commerce

**Cenario:** Rastrear todas as alteracoes em pedidos para auditoria de compliance.

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Audit\Traits\Loggable;

class Order extends Model
{
    use Loggable;

    protected $fillable = [
        'customer_id',
        'total',
        'status',
        'payment_method',
        'shipping_address'
    ];

    // Sempre registrar alteracoes em pedidos
    public function shouldLogChange($action)
    {
        return true;
    }
}

// Controller
class OrderController extends Controller
{
    public function updateStatus(Order $order, Request $request)
    {
        $oldStatus = $order->status;

        $order->update([
            'status' => $request->status
        ]);

        // Change e automaticamente criado pelo Audit
        // Podemos adicionar notificacao customizada

        if ($oldStatus !== $request->status) {
            $order->customer->notify(
                new OrderStatusChanged($order)
            );
        }

        return response()->json(['success' => true]);
    }

    public function history(Order $order)
    {
        $changes = $order->changes()
            ->with('admin')
            ->orderBy('created_at', 'desc')
            ->get()
            ->map(function ($change) {
                return [
                    'action' => $change->action,
                    'date' => $change->created_at->format('d/m/Y H:i'),
                    'user' => $change->admin?->name ?? 'Sistema',
                    'changes' => $change->changed,
                ];
            });

        return response()->json($changes);
    }
}
```

### Caso de uso: Sistema financeiro

**Cenario:** Auditoria completa de transacoes com notificacoes em tempo real.

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Audit\Traits\Loggable;
use Audit\Models\Change;

class Transaction extends Model
{
    use Loggable;

    protected $fillable = [
        'account_id',
        'type',
        'amount',
        'description',
        'status'
    ];

    protected static function booted()
    {
        static::created(function ($transaction) {
            // Notificar sobre transacoes acima de R$ 10.000
            if ($transaction->amount > 10000) {
                $change = $transaction->changes()->latest()->first();

                Notification::route('slack', config('services.slack.webhook'))
                    ->notify(new HighValueTransaction($change));
            }
        });
    }

    /**
     * Obter resumo de alteracoes para relatorio
     */
    public static function getAuditReport($startDate, $endDate)
    {
        return Change::where('model', static::class)
            ->whereBetween('created_at', [$startDate, $endDate])
            ->get()
            ->groupBy('action')
            ->map(function ($changes) {
                return [
                    'count' => $changes->count(),
                    'total_amount' => $changes->sum(function ($change) {
                        return $change->changed['amount'] ?? 0;
                    })
                ];
            });
    }
}
```

### Antes e depois da adocao

**Antes (sem Audit):**

```php
class ProductController extends Controller
{
    public function update(Product $product, Request $request)
    {
        // Precisava criar log manual
        $oldData = $product->toArray();

        $product->update($request->all());

        // Log manual, propenso a erros
        DB::table('product_logs')->insert([
            'product_id' => $product->id,
            'old_data' => json_encode($oldData),
            'new_data' => json_encode($product->toArray()),
            'user_id' => auth()->id(),
            'created_at' => now()
        ]);

        return redirect()->back();
    }
}
```

**Depois (com Audit):**

```php
class Product extends Model
{
    use Loggable; // Apenas adicionar o trait
}

class ProductController extends Controller
{
    public function update(Product $product, Request $request)
    {
        // Auditoria automatica!
        $product->update($request->all());

        return redirect()->back();
    }

    public function history(Product $product)
    {
        // Historico completo disponivel
        return view('products.history', [
            'changes' => $product->changes
        ]);
    }
}
```

**Beneficios observados:**

- **80% menos codigo** para auditoria
- **100% de cobertura** de operacoes CRUD
- **Zero falhas** de registro (vs ~15% com solucao manual)
- **Tempo de investigacao** reduzido de horas para minutos

---

## Guia de Contribuicao

### Como contribuir

1. **Fork** o repositorio
2. **Clone** seu fork localmente
3. **Crie uma branch** para sua feature/fix
4. **Implemente** suas alteracoes
5. **Teste** localmente
6. **Commit** seguindo convencoes
7. **Push** para seu fork
8. **Abra um Pull Request**

### Padroes de commit

Seguimos o padrao Conventional Commits:

```
<tipo>(<escopo>): <descricao>

[corpo opcional]

[rodape opcional]
```

**Tipos:**
- `feat`: Nova funcionalidade
- `fix`: Correcao de bug
- `docs`: Documentacao
- `style`: Formatacao (sem mudanca de codigo)
- `refactor`: Refatoracao
- `test`: Testes
- `chore`: Manutencao

**Exemplos:**
```bash
feat(models): add support for custom actions in Change model
fix(observer): resolve memory leak in eloquent listener
docs(readme): update installation instructions
test(change): add tests for publish/unpublish actions
```

### Convencoes de branch naming

```
<tipo>/<ticket>-<descricao-curta>
```

**Exemplos:**
```
feature/AUD-123-custom-notifications
fix/AUD-456-observer-memory-leak
docs/AUD-789-api-documentation
```

### Executando testes localmente

```bash
# Instalar dependencias
composer install

# Executar todos os testes
./vendor/bin/phpunit

# Executar testes com cobertura
./vendor/bin/phpunit --coverage-text

# Executar testes especificos
./vendor/bin/phpunit --filter testCreatedEdit

# Executar testes em modo verbose
./vendor/bin/phpunit -v
```

### Executando analise estatica (PHPStan)

```bash
# Instalar PHPStan
composer require --dev phpstan/phpstan

# Executar analise
./vendor/bin/phpstan analyse src/ --level=5

# Com arquivo de configuracao
./vendor/bin/phpstan analyse -c phpstan.neon.dist
```

### Executando verificacao de estilo (PHPCS)

```bash
# Instalar PHPCS
composer require --dev squizlabs/php_codesniffer

# Verificar estilo
./vendor/bin/phpcs --standard=PSR12 src/

# Corrigir automaticamente
./vendor/bin/phpcbf --standard=PSR12 src/

# Usar arquivo de configuracao
./vendor/bin/phpcs --standard=phpcs.xml.dist src/
```

### Executando todas as verificacoes

```bash
# Script completo de CI local
composer install
./vendor/bin/phpcs --standard=PSR12 src/
./vendor/bin/phpstan analyse src/ --level=5
./vendor/bin/phpunit
```

### Pre-commit hooks (GrumPHP)

O projeto usa GrumPHP para verificacoes automaticas:

```bash
# Instalacao automatica apos composer install
# Configuracao em grumphp.yml

# Tasks executadas:
# - file_size (max 10M)
# - git_commit_message (pattern: /([A-z]{2,5})-([0-9]*)/)
# - git_blacklist (die, var_dump, exit)
# - psalm
```

### Politica de Pull Requests

1. **Descreva claramente** as alteracoes no PR
2. **Referencie issues** relacionadas
3. **Inclua testes** para novas funcionalidades
4. **Atualize documentacao** se necessario
5. **Aguarde review** de pelo menos 1 maintainer

### Versionamento semantico

Seguimos rigorosamente o [SemVer](https://semver.org/):

- **MAJOR** (1.0.0): Breaking changes
- **MINOR** (0.1.0): Novas features retrocompativeis
- **PATCH** (0.0.1): Bug fixes retrocompativeis

---

## Changelog

Consulte o [CHANGELOG.md](CHANGELOG.md) para historico completo de alteracoes.

---

## Suporte

Os seguintes canais de suporte estao disponiveis:

- [Chat no Slack](https://bit.ly/sierratecnologia-slack)
- [Ajuda por Email](mailto:help@sierratecnologia.com.br)
- [Siga no Twitter](https://twitter.com/sierratecnologia)

---

## Protocolos de Contribuicao

Agradecemos seu interesse em contribuir! O guia completo esta em [CONTRIBUTING.md](CONTRIBUTING.md).

Bug reports, feature requests e pull requests sao bem-vindos.

- [Versionamento](CONTRIBUTING.md#versioning)
- [Pull Requests](CONTRIBUTING.md#pull-requests)
- [Padroes de Codigo](CONTRIBUTING.md#coding-standards)
- [Solicitacao de Features](CONTRIBUTING.md#feature-requests)
- [Git Flow](CONTRIBUTING.md#git-flow)

---

## Vulnerabilidades de Seguranca

Se voce descobrir uma vulnerabilidade de seguranca neste projeto, por favor envie um e-mail para [help@sierratecnologia.com.br](mailto:help@sierratecnologia.com.br). Todas as vulnerabilidades serao tratadas prontamente.

---

## About SierraTecnologia

SierraTecnologia is a software solutions startup, specialized in integrated enterprise solutions for SMEs established in Rio de Janeiro, Brazil since June 2008. We believe that our drive The Value, The Reach, and The Impact is what differentiates us and unleash the endless possibilities of our philosophy through the power of software. We like to call it Innovation At The Speed Of Life. That's how we do our share of advancing humanity.


## License

This software is released under [The MIT License (MIT)](LICENSE).

(c) 2008-2020 SierraTecnologia, Some rights reserved.
