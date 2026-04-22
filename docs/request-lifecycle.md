# リクエストのライフサイクル

## エントリーポイント

`public/index.php`
- `require vendor/autoload.php` → Composerオートローダー読み込み
- `$app = require_once bootstrap/app.php` → Applicationインスタンス生成
- `$app->handleRequest(Request::capture())` → リクエスト処理開始

---

## Applicationの初期化

`bootstrap/app.php`
- `Application::configure()` (静的メソッド) でApplicationBuilderを生成
- メソッドチェーンで設定を積み上げて `create()` でApplicationインスタンスを返す

```php
Application::configure(basePath: dirname(__DIR__))
    ->withRouting(...)
    ->withMiddleware(...)
    ->withExceptions(...)
    ->create();
```

---

## ApplicationBuilder

`Illuminate\Foundation\Configuration\ApplicationBuilder`

`configure()` の内部で以下が呼ばれる：

```
withKernels() > withEvents() > withCommands() > withProviders()
```

### withKernels()
- HttpKernelとConsoleKernelをDIコンテナに登録
- インターフェースと実装クラスの対応を `singleton()` で登録

```php
$this->app->singleton(
    \Illuminate\Contracts\Http\Kernel::class,   // インターフェース
    \Illuminate\Foundation\Http\Kernel::class,  // 実装クラス
);
```

- Kernelインターフェース (`Illuminate\Contracts\Http\Kernel`) には4つのメソッドが定義されている
  - `bootstrap()`
  - `handle()`
  - `terminate()`
  - `getApplication()`

### withEvents()
- `booting()` にコールバックを登録する遅延実行パターン
- `AppEventServiceProvider` をbootタイミングで登録

```php
$this->app->booting(function () {
    $this->app->register(AppEventServiceProvider::class);
});
```

### withCommands()
- `ConsoleKernel` のインスタンスが生成されたときに実行されるコールバックを積む
- `afterResolving()` を使った遅延実行パターン

```php
$this->app->afterResolving(ConsoleKernel::class, function ($kernel) use ($commands) {
    // ConsoleKernelが解決されたタイミングで実行される
});
```

内部実装：
```php
// Illuminate\Container\Container
$this->afterResolvingCallbacks[$abstract][] = $callback;
```

### withProviders()
- 追加のServiceProviderを登録

### withRouting()
- 各種ルーティングファイルを渡す

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
)
```

---

## DIコンテナの仕組み

`Illuminate\Container\Container` がDIコンテナの本体。`Application` はこれを継承している。

```
Illuminate\Container\Container   ← DIコンテナの本体
  ↑ 継承
Illuminate\Foundation\Application
```

### 登録（singleton / bind）

```php
$this->bindings[$abstract] = [
    'concrete' => $concrete,
    'shared'   => true, // singletonの場合
];
```

`singleton()` は `$bindings` という連想配列にインターフェースと具象クラスの対応を登録するだけ。この時点ではインスタンスは生まれない。

### 解決（make）

```
make($abstract)
  → resolve($abstract)
    → getContextualConcrete()  // コンテキストDIの確認
    → getConcrete()            // $bindingsから具象クラスを取得
    → build($concrete)         // インスタンス化
```

### インスタンス化（build）

**リフレクションでコンストラクタの引数を調べ、必要なインスタンスを再帰的に取得する。**

```
Kernel のコンストラクタを調べる
  → Application と Router が必要とわかる
    → Application のコンストラクタを調べる（再帰）
      → 必要なものを取得・インスタンス化
    → Router のコンストラクタを調べる（再帰）
      → 必要なものを取得・インスタンス化
  → 全部揃ったら Kernel をインスタンス化
```

```php
$reflector = new ReflectionClass($concrete);
$dependencies = $constructor->getParameters(); // コンストラクタの引数一覧を取得

// 引数を再帰的に解決
$instances = $this->resolveDependencies($dependencies);
  → resolveClass() → make() ← 再帰

// 全部揃ったらインスタンス化（newと同じだが引数を配列で渡せる）
$reflector->newInstanceArgs($instances);
```

### 再帰の全体像

```
make(Kernel)
  → build(Kernel)
    → resolveDependencies()
      → resolveClass(Application) → make(Application) ← 再帰
      → resolveClass(Router)      → make(Router)       ← 再帰
    → newInstanceArgs([$app, $router])
    → Kernelのインスタンス完成
```

### singletonが重要な理由

同じクラスが何度も要求されても、最初に作ったインスタンスを使い回す。再帰が何段にもなっても同じインスタンスが返ってくる。

### buildStackとfinallyの役割

```php
try {
    $this->buildStack[] = $concrete; // 今インスタンス化中のクラスを積む
    $instances = $this->resolveDependencies($dependencies);
} finally {
    array_pop($this->buildStack); // 成功でも失敗でも必ず取り出す
}
```

`buildStack` はコンテキストDI（`getContextualConcrete()`）で「今誰がインスタンス化中か」を判断するために使う。`finally` で必ずスタックを戻すことで、例外が起きてもコンテキストが狂わない。

---

## ミドルウェアパイプライン

`Illuminate\Pipeline\Pipeline`

### 全体の流れ

```php
(new Pipeline($this->app))
    ->send($request)         // $this->passable = $request
    ->through($this->middleware) // ミドルウェアの配列をセット
    ->then($this->dispatchToRouter()) // ゴール地点（Router）を渡す
```

### then() の仕組み

```php
$pipeline = array_reduce(
    array_reverse($this->pipes()), // 逆順にする
    $this->carry(),                // 包む処理
    $this->prepareDestination($destination) // 初期値 = Router
);

$pipeline($this->passable); // 実行
```

**逆順で包むことで、実行順は正順になる。**

```
逆順で包む:
  Router ← middleware3 ← middleware2 ← middleware1

実行すると:
  middleware1 → middleware2 → middleware3 → Router
```

### carry() の2重クロージャ

```php
return function ($stack, $pipe) {         // 外側: array_reduceが呼ぶ（組み立て用）
    return function ($passable) use ($stack, $pipe) { // 内側: 実行時に呼ばれる
        return $pipe($passable, $stack);  // middlewareに次の層を渡す
    };
};
```

- 外側: `$stack`（前の層）と `$pipe`（今のmiddleware）を受け取る
- 内側: `$passable`（$request）を受け取って `$pipe` に渡す
- `$stack` が「次の層（$next）」としてmiddlewareに渡される

### $stackの積み重なり

```
1周目: $stack = Router
2周目: $stack = fn($passable) => middleware3($passable, Router)
3周目: $stack = fn($passable) => middleware2($passable, 上のクロージャ)
結果:  $stack = fn($passable) => middleware1($passable, 上のクロージャ)
```

middlewareの中で `$next($request)` と呼ぶだけで次の層に進める。

### トランザクション対応

```php
$this->withinTransaction !== false
    ? DBトランザクション内で $pipeline を実行
    : 普通に $pipeline を実行
```

---

## 開放閉鎖原則（OCP）

**「変更に閉じて、拡張に開いている」**

Laravelで同じパターンが2箇所に出てくる：

### Bootstrapper

```php
protected $bootstrappers = [
    LoadEnvironmentVariables::class,
    LoadConfiguration::class,
    // 追加したければここに足すだけ
];
```

### ミドルウェアパイプライン

```php
->through($this->middleware)
// 追加したければ配列に足すだけ
```

### OCPを実現するパターン

```
1. 変わる部分を配列に切り出す
2. 全部同じインターフェース（or 同じメソッド名）で揃える
3. foreach や array_reduce で一律に処理する
```

追加・削除が配列の操作だけで済む。呼び出し側のコードは変わらない。

---

## ルーティング

### フェーズ1: 起動時（ルートの登録）

```
withRouting(web: 'routes/web.php')
  → boot時に RouteFileRegistrar::register()
    → require 'routes/web.php'
      → Route::get('/users', [UserController::class, 'index']) が実行される
        → Router::addRoute() → RouteCollection に登録
```

`RouteCollection` がURLとコントローラの対応表。

### フェーズ2: リクエスト時（ルートの検索・実行）

```
GET /users にリクエストが来る
  → Router::dispatch()
    → RouteCollection から 'GET /users' に一致するルートを探す
    → Route::run()
      → isControllerAction() で分岐
        → runController() → コントローラのメソッドを実行
        → runCallable()   → クロージャを実行
```

### parseCallback()

```php
'UserController@index' → ['UserController', 'index']
```

`@` で分割してコントローラクラスとメソッドを取り出す。

---

## Facadeパターン

`Illuminate\Support\Facades\Facade`

**全Facadeの親クラス。** `Route`、`DB`、`Cache`など全部このクラスを継承。

### 仕組み

```
Route::get()
  → __callStatic('get', [...])  // 存在しないメソッドが呼ばれると自動発動
    → getFacadeRoot()
      → static::getFacadeAccessor()  // レイトスタティックバインディング
        → 'router' を返す（継承先のRouteクラスで定義）
      → resolveFacadeInstance('router')
        → キャッシュに있으면 キャッシュから返す
        → なければ DIコンテナから取得して キャッシュに保存
    → $router->get() を実行
```

### defaultAliases()

`src/Illuminate/Support/Facades/Facade.php` に全Facadeが定義されている。
`Route`、`DB`、`Cache`、`Log`など全部同じパターン。

### RegisterFacades bootstrapper

```php
Facade::clearResolvedInstances(); // キャッシュクリア
Facade::setFacadeApplication($app); // static::$app にアプリをセット
AliasLoader::getInstance([...])->register(); // エイリアス登録
```

起動シーケンスの4番目。ServiceProvider（5・6番）より前に実行される理由は、ServiceProviderの中でFacadeを使うから。

### AliasLoader

`spl_autoload_register` でオートローダーに登録。`Route` という短い名前で `Illuminate\Support\Facades\Route` が使えるのはこのおかげ。

---

## PHP 8系の新機能（ソースで出てきたもの）

| 機能 | 例 | バージョン |
|------|------|------|
| コンストラクタプロモーション | `__construct(protected $app)` | 8.0 |
| アロー関数 | `fn() =>` | 8.0 |
| ファーストクラスCallable | `$this->load(...)` | 8.1 |
| `new static` | 継承先のクラスをインスタンス化 | - |

---

## コントローラの実行

`Illuminate\Routing\ControllerDispatcher::dispatch()`

```php
$parameters = $this->resolveParameters($route, $controller, $method);

if (method_exists($controller, 'callAction')) {
    return $controller->callAction($method, $parameters);
}
```

`callAction()` の中身：

```php
public function callAction($method, $parameters)
{
    return $this->{$method}(...array_values($parameters));
}
```

- `$this->{$method}()` → 変数でメソッドを動的に呼ぶ
- `...$parameters` → スプレッド演算子で配列を引数として展開

---

## レスポンスの送信

`Symfony\Component\HttpFoundation\Response::send()`

```php
// sendHeaders()
header('HTTP/1.1 200 OK', true, 200);
header('Content-Type: application/json');

// sendContent()
echo $content; // ← 最終的にはechoするだけ
```

---

## リクエストのライフサイクル全体

```
public/index.php
  → bootstrap/app.php（Application初期化・ルート登録）
  → Request::capture()（Requestインスタンス生成）
  → $app->handleRequest()
    → Kernel::handle()
      → bootstrap()（.env・設定・Facade・ServiceProvider）
      → Pipeline（グローバルミドルウェア）
        → Router::dispatch()
          → findRoute()（RouteCollectionからURLに一致するルートを検索）
          → Pipeline（ルート固有ミドルウェア）
            → Route::run()
              → ControllerDispatcher::dispatch()
                → container->make()（コントローラをDIコンテナで生成）
                → callAction()（コントローラのメソッドを動的に実行）
                  → レスポンス生成
  → $response->send()
    → header()（HTTPヘッダー送信）
    → echo（ボディ出力）
```

---

## Eloquent

### User::where() の流れ

```
User::where('name', 'foo')
  → Model::__callStatic() → (new User)->where()
  → Model::__call() → forwardCallTo($this->newQuery(), 'where', ...)
    → newQuery()
      → newQueryWithoutScopes()
        → newModelQuery()
          → newBaseQueryBuilder() → getConnection()->query() ← DB接続
          → newEloquentBuilder(baseBuilder)
        → with() / withCount()（デフォルトEagerロード）
      → registerGlobalScopes()（SoftDelete等のグローバルスコープ適用）
  → EloquentBuilder::where() が実行される
```

### 2層のQueryBuilder

```
newBaseQueryBuilder()  → SQLを組み立てるだけ（DB層）
newEloquentBuilder()   → Model・リレーション・スコープを扱える（Eloquent層）
```

EloquentBuilderはBaseQueryBuilderをラップしてEloquent専用の機能を追加している。

### get() の流れ

```php
$items = new Collection(
    $this->processor->processSelect($this, $this->runSelect())
);
```

- `runSelect()` → PDOでSQL実行・生の配列を返す
- `processSelect()` → 生の配列をModelインスタンスに変換（hydrate）
- `new Collection()` → Collectionに詰めて返す

### Connection::select() でSQLが実行される

```php
$statement = $this->getPdoForSelect($useReadPdo)->prepare($query);
$this->bindValues($statement, $this->prepareBindings($bindings));
$statement->execute();
return $statement->fetchAll();
```

最終的にはPHPの標準DB接続ライブラリPDOを使っているだけ。

### Writer/Reader の使い分け

```php
// Readerで実行（デフォルト）
User::where('name', 'foo')->get();

// Writerで実行
User::onWriteConnection()->where('name', 'foo')->get();
```

`getPdoForSelect($useReadPdo)` でWriter/Readerを切り替えている。
DB障害対応で調査したレプリケーション遅延問題はこのレベルで起きていた。

### グローバルスコープ

```php
// SoftDeletesトレイトがグローバルスコープを追加
// WHERE deleted_at IS NULL が全クエリに自動で付く
User::where('name', 'foo')->get();
// → SELECT * FROM users WHERE deleted_at IS NULL AND name = 'foo'
```

---

## 設計パターンのまとめ

| パターン | 説明 | 使われている箇所 |
|---------|------|----------------|
| DIコンテナ | インターフェース→実装クラスの対応を登録 | withKernels() |
| singleton | 同じインスタンスを使い回す | withKernels() |
| 遅延実行 | コールバックを積んで特定タイミングで実行 | withEvents() / withCommands() |
| booting | boot処理開始直前のフック | withEvents() |
| booted | boot処理完了後のフック | withBroadcasting() |
| afterResolving | DIコンテナがインスタンス生成後のフック | withCommands() |
