# 抜粋と説明の例

## 出力例

元のRubyの注文処理を使い、同じコードに付ける説明の違いを示す。非本質な部分は `...` で省略している。

### 悪い例

```ruby
# 前提
# - cart.items=[ノート×3]、price=500、stock=5、guest?=false、member?=true
# - coupon_code=nil、subtotal=1500、POINT_RATE=0.01

def place(cart, coupon_code)
  ...
  items = cart.items
  items.each do |item|
    if item.quantity > item.product.stock # 3 > 5は偽
      ...
    end
  end
  ...
  total = PriceCalculator.new(user).calculate(cart, coupon_code) # calculateする
  point = PointService.new(user).earn(total) # ポイント計算
  ...
  Order.create!(..., total: total, point: point)
end
```

- 前提に変数や値を詰め込み、何の場面を追うか、どの値が何を表すかを説明していない。
- 「3 > 5は偽」だけでは、注文数と在庫を比べていることや、何を防ぐ分岐かが分からない。
- メソッド名の言い換えだけでは、呼び出す相手の役割や渡す内容が分からない。

### 良い例

同じ注文処理を、呼び出し順に追う。前提では場面を短く示し、在庫・小計・付与率などは、それを使う箇所で説明する。
型コメントの例では、カートを `Cart`、商品一覧を `Array[CartItem]`、金額とポイントを `Integer`、クーポンを `String?` とする。

- <details>
  <summary><code>OrderService.place</code><br>在庫を確認し、支払額と付与ポイントを求めて注文を作る<br>（app/services/order_service.rb）</summary>

  ```ruby
  # 前提
  # - カートの商品一覧（cart.items）には、単価500円（item.product.price）のノートが3冊（item.quantity）だけ入っている。
  # - ユーザーは会員としてログインしている（user.guest?はfalse、user.member?はtrue）。
  # - クーポン（coupon_code）は入力していないため、値がない状態（nil）とする。

  # 注文する商品を確認し、支払額と付与ポイントを求めて注文を作る。
  # 注文する商品を入れたカート（cart）と、入力されたクーポン（coupon_code）を受け取る。
  def place(cart, coupon_code) # cart: Cart, coupon_code: String?
    ...
    # カートから商品一覧（cart.items）を取り出し、注文内容（items）として確認する。
    # 今回は注文数3冊（item.quantity）のノートだけが入っている。
    items = cart.items # items: Array[CartItem]
    items.each do |item|
      # 注文数（item.quantity）が在庫数（item.product.stock）を超えていないか確認する。
      # 今回は注文数が3冊（item.quantity）、在庫数が5冊（item.product.stock）なので、この分岐には入らない。
      if item.quantity > item.product.stock
        ...
      end
    end
    ...
    # 支払額の計算（PriceCalculator.calculate）に、カートとクーポンを渡す。
    # クーポン（coupon_code）は未入力なので、nilのまま渡す。（↓ PriceCalculator.calculate）
    total = PriceCalculator.new(user).calculate(cart, coupon_code) # total: Integer
    # 付与ポイントの計算（PointService.earn）に、支払額（total）を渡す。（↓ PointService.earn）
    point = PointService.new(user).earn(total) # point: Integer
    ...
    # 計算した支払額（total）と付与ポイント（point）を使って注文を保存する（Order.create!）。
    Order.create!(..., total: total, point: point)
  end
  ```

  </details>

  - <details>
    <summary><code>PriceCalculator.calculate(..., nil)</code><br>小計から割引額を引いて支払額を求める<br>（app/models/price_calculator.rb）</summary>

    ```ruby
    # カート内の商品代金から割引額を引き、支払額を返す。
    def calculate(cart, coupon_code) # cart: Cart, coupon_code: String?
      # 商品ごとの単価（item.product.price）に注文数（item.quantity）を掛け、合計する。
      # 今回は単価500円（item.product.price）で注文数3冊（item.quantity）なので、小計は1,500円（subtotal）となる。
      subtotal = cart.items.sum { |item| item.product.price * item.quantity } # subtotal: Integer

      # 割引額の計算（DiscountResolver.resolve）に、小計とクーポンを渡す。（↓ DiscountResolver.resolve）
      discount = DiscountResolver.new(@user).resolve(subtotal, coupon_code) # discount: Integer
      ...
      # 小計（subtotal）から割引額（discount）を引き、支払額を求める。
      # 割引が小計を超えても負の金額を返さないよう、0と比べて大きい方を選ぶ。
      [subtotal - discount, 0].max
    end
    ```

    </details>

    - <details>
      <summary><code>DiscountResolver.resolve(1500, nil)</code><br>利用者とクーポンの条件から割引額を決める<br>（app/models/discount_resolver.rb）</summary>

      会員割引の判定は、今回の変更で足したもの。

      ```ruby
      # 利用者とクーポンの条件を確認し、今回の注文の割引額を返す。
      def resolve(subtotal, coupon_code) # subtotal: Integer, coupon_code: String?
        # 会員としてログインしていない利用者かどうか（@user.guest?）を調べる。
        # 今回は会員なので、この分岐へは入らない。
        if @user.guest?
          ...
        end
        # クーポンが未入力か、空かを調べる（coupon_code.blank?）。
        # 今回のクーポン（coupon_code）はnilなので、この条件に当てはまる。
        if coupon_code.blank?
          # 割引額0円（DiscountResolver.resolveの戻り値）を返し、この関数の処理は終わる。
          return 0
        end
        ...
        # 会員かどうか（@user.member?）を調べ、会員なら小計に会員割引率（MEMBER_RATE）を掛ける。
        # ただし、今回はクーポン未入力の分岐で返したため、会員でもここへは届かない。
        if @user.member?
          return (subtotal * MEMBER_RATE).floor
        end
        ...
      end
      ```

      </details>

  - <details>
    <summary><code>PointService.earn(1500)</code><br>支払額から付与ポイントを求める<br>（app/services/point_service.rb）</summary>

    ```ruby
    # 支払額に応じて、今回の注文に付けるポイントを求める。
    # 価格計算から返った支払額（total）を受け取る。今回は割引がないので1,500円となる。
    def earn(total) # total: Integer
      # 会員としてログインしていない場合（@user.guest?）は、ポイントを付けない。
      # 今回は会員なので、この分岐へは入らない。
      if @user.guest?
        return 0
      end
      ...
      # ポイントの付与率（POINT_RATE）は、1%を表す0.01とする。
      # 支払額1,500円（total）に付与率0.01（POINT_RATE）を掛け、小数点以下を切り捨てる。
      # 計算結果は15ポイント（PointService.earnの戻り値）となる。
      (total * POINT_RATE).floor
    end
    ```

    </details>

### 変数の由来と定型処理の省略の例

MCPサーバーの設定を扱うGoのコードで、変数の由来・説明の粒度・省略の違いを示す。`cfg.Servers` は、サーバー名をキー、設定を値とする `map[string]ServerConfig` とする。この省略規則はGo以外の言語にも適用する。

#### 悪い例

```go
names := ... // names: []string
// 保存先と戻り先を用意する。
tokenPath := strings.TrimSpace(cfg.TokenPath) // tokenPath: string
if tokenPath == "" { ... }
redirectURL := strings.TrimSpace(cfg.RedirectURL) // redirectURL: string
if redirectURL == "" { ... }
```

- `names` の型だけでは、何の名前をどこから集めるか分からない。
- 異なる役割の変数を一文でまとめ、何の保存先・戻り先か説明していない。
- 変数定義に付随する定型的な補完処理の条件だけが残り、読む箇所が増えている。

#### 良い例

```go
// 設定したMCPサーバーの名前を集め、名前順に並べる。
names := make([]string, 0, len(cfg.Servers))
for serverName, sc := range cfg.Servers { // serverName: string, sc: ServerConfig
    if err := sc.validate(serverName); err != nil { ... } // err: error
    names = append(names, serverName)
}
sort.Strings(names)

// トークンを保存するファイルのパス（tokenPath）を設定から読む。
tokenPath := strings.TrimSpace(cfg.TokenPath) // tokenPath: string
...
// 認可したあとにブラウザが戻るURL（redirectURL）を設定から読む。
redirectURL := strings.TrimSpace(cfg.RedirectURL) // redirectURL: string
...
for _, serverName := range names {
    sc := cfg.Servers[serverName] // sc: ServerConfig
    ...
    // 今回はenabledを指定していないので有効。この分岐には入らない。
    if !sc.enabled() { ... }
    ...
}
```

- 名前の一覧は、初期化・追加・ソートまで残す。同じ目的の準備処理なので、説明は先頭の一文にまとめる。
- 保存先と戻り先URLは役割を個別に説明する。直後の定型的な補完処理は、`if` 全体を `...` に省略し、条件や通るかどうかの説明を足さない。
- サーバー設定の検証や、有効・無効による接続判断は、変数定義に付随する定型処理ではない。元の省略基準に従い、この例では条件を残して本体を省く。有効・無効の判断には、今回通らない理由も示す。
- `make([]string, ...)` は型が直接見えるので型コメントを付けない。`range names` も元の型が近くに見えるので付けない。一方、`strings.TrimSpace` は標準関数でも戻り値に型を付ける。

上記のRubyの良い例も参照する。`coupon_code: String?` と、前提の「今回はnil」で一般の型と今回の値を分け、`items: Array[CartItem]` の直後の `each` では自明な引数の型を省いている。折りたたみの例では、3行の見出しを `<summary>` にまとめ、子項目を親の `</details>` の外に置いている。


## 空の宣言だけを残さず、中身を作るところまで載せる

MCPサーバーのツールを絞る `server.listTools` の抜粋。今回は既存の接続を使い、許可名の設定（s.cfg.AllowedTools）は `list_events` と `create_event` とする。

### 悪い例

```go
allowed := map[string]bool{}
...
if len(allowed) > 0 && !allowed[t.Name] {
    continue
}
```

表の宣言はあるが、値を入れる処理がない。読者には空のmapのままに見え、条件の説明がつながらない。

### 良い例

```go
// 既存のMCPサーバーとの接続（session）を得る。
session, err := s.currentSession(ctx) // session: *sdk.ClientSession, err: error
...
// 設定した許可名を、名前から許可を調べられる表（allowed）に登録する。
allowed := map[string]bool{}
for _, toolName := range s.cfg.AllowedTools { // toolName: string
    allowed[toolName] = true
}
...
// 取得したツールの情報（t）と、取得時のエラー（err）を順に受け取る。
for t, err := range session.Tools(ctx, nil) { // t: *sdk.Tool, err: error
    ...
    // 許可名を設定しているので、表にないdelete_eventなどは飛ばす。
    // list_eventsとcreate_eventは登録済みなので、この分岐には入らない。
    if len(allowed) > 0 && !allowed[t.Name] {
        continue
    }
    ...
}
```

接続取得の直後にある定型的な `if err != nil` は、`if` ごと最初の `...` に含める。一方、ツールを選別する `if` は今回のロジックなので条件と処理を残す。型コメントは、戻り値を受ける宣言に添え、自明なmapリテラルには付けない。

`if err := json.NewEncoder(w).Encode(payload); err != nil { ... }` のように、書き込み本体が `if` の初期化部にある場合は、変数定義のあとに続く定型チェックとは区別する。`if` 全体を機械的に消して本処理まで落としたり、本処理を外へ移してコードを作り替えたりせず、元の抜粋基準で判断する。
