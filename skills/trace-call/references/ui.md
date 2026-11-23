# 画面の描画・操作・スクリーンショット

### コンポーネント（React・Vue）の呼び出し

- React や Vue では、コンポーネントを描くこと（テンプレートや JSX の中で子のコンポーネントを置くこと）も関数呼び出しとして扱う。普通の関数（イベントで呼ぶメソッド、computed、hooks、store の action や mutation など）の呼び出しも、これまでどおり関数呼び出しとして扱う。
  - スクリプトの関数だけをたどると、どの画面の部品がどの部品を置き、どこでイベントが起きるかが抜け落ちる。画面の構造が読み取れるよう、コンポーネントの描画を入れ子の骨組みにする。
- コンポーネントの描画は、`コンポーネント名.template`（Vue）や `コンポーネント名.render`（React の関数コンポーネントの本体）を項目の名前にする。コード断片には、テンプレートや JSX のうち今回の状況で意味を持つ部分を抜粋する。
- 項目の名前は、呼び出し元のコードに書かれている名前にそろえる。
  - コンポーネントは、親のテンプレートや JSX で使っている名前（`ValueSlot` など）にする。ファイル名と違う場合も、項目に添えるファイルのパスで対応が分かる。いちばん外側のコンポーネントは、ファイル名から付ける（`branch.vue` なら `Branch`）。ファイル名の先頭の `_` や、`-` の区切りは落として、単語の頭を大文字にする（`_item-modal.vue` なら `ItemModal`）。
  - store の関数は `ストアの名前.関数名`（`cart.addItem` など）とする。名前空間付きの store（`intents/branchCondition` など）は、最後の部分だけを名前にする（`branchCondition.availableOperators`）。ファイルの既定のエクスポート（default export）の関数は、呼び出し元で import している名前にする。
- computed と store の getter は、同じ規則で扱う。

#### 既定：ある状態での描画の過程を追う

ユーザーが操作を指定していない場合は、UI 操作に応じた呼び出しではなく、「ある状態のとき、どの部品が何をどう描くか」という描画の過程を追う。

- 起点は、状態が決まったあとの部品の描画にする。その状態になるまでの操作（一覧で行を選ぶ、ボタンを押す、など）は追わない。状態がどうやって作られたかは、前提のコメントで1行触れるだけにする（例：`store には、開いた条件行が入っている（setItem が入れる）`）。
- 前提には、操作ではなく状態を書く。描画を決める store・props・data の中身を、コードの形（オブジェクトのリテラルなど）で書き、値ごとに意味をコメントで添えてよい。
  - 描画を決めない値（データベースの ID など）は、実際の値を調べず「宿泊希望日のスロットの ID」のように意味で書いてよい。描画を決める値（演算子、種類、量など）は、具体的な値で書く。
- 子の並び順は、描画で動く順にする。
  1. 子のコンポーネントのうち、テンプレートより先に動くもの（`created`・`setup`・`data` の初期化など）
  2. そのコンポーネントの描画（`〜.template`・`〜.render`）
- 描画の項目の子には、そのテンプレートや JSX が描くときに評価するものを、画面の上から下の順に並べる。
  - 置く子のコンポーネント（その子の `created` と描画）
  - 画面に出す中身（選択肢の一覧、表示文、入力欄に出す数など）を作る computed・getter・関数。短いもの（文字列を数にするだけ、など）も項目にし、今の状態での値を `# => 値` で示す。
  - 出す・出さないや、押せる・押せないの判定（`v-if`・`:disabled` など）に使うだけの computed・getter（左辺の型を返すだけ、など）は項目にせず、判定の行のコメントで「左辺の型（variableType）が 'date' なので出る」のように値を示す。
- 同じ computed や getter を複数の場所で使う場合は、最初に使う場所（`created` が使うなら `created` の項目）の子に置く。2回目以降は項目にせず、使う側のコメントで「〜の項目の offset（-7）」のように参照する。
- どこまで深く追うかは、依頼された対象で決める。
  - 依頼された対象の部品と、それが使う store・関数は追う。
  - 対象の外の共通のコンポーネント（ライブラリの部品や、スロットの選択欄のような汎用の部品）は、置かれることと、渡す値をコメントで示すだけにして、項目にしない。
  - 対象の外のファイルにある関数（`lib/` の関数など）でも、画面に出す中身を作るものは項目にする。
  - 対象の中でも、今回の状態によって結果が変わらない補助の関数（型ごとの演算子の一覧を引くだけ、ID からスロットを引くだけ、など）は、呼び出しの行のコメントで何を返すかを1文で書き、項目にしない。今回の状態で結果が変わるもの（比較対象がスロットなので選択肢を絞る、など）は項目にする。
  - 項目にした関数の中で呼ぶ、同じファイルの小さな補助関数（文言の一部を作るだけ、など）は、項目にせず、その関数のコード断片に定義ごと含めて値を示す。
- イベント（クリックや入力の変更など）で呼ぶ関数は、たどらない。テンプレートや JSX の断片に `@on-change="..."` などが見えていればよく、項目にはしない。
- 描画の例では、計算過程を後の項目でたどる場合も、画面の現在の表示は先に示してよい。これは一般の呼び出しで結果を先出ししない規則の例外とする。
- テンプレートや JSX の断片には、今の状態で何が出るかを、コメントで書く（「『−』が出る」「印が付いている」「この欄は出ない」など）。どの値で出す・出さないが決まるかも書く。今回の状態で置かれない子のコンポーネントにも、置かれないことと理由を書く。

#### 操作を追う場合

ユーザーが操作（「保存を押したとき」など）を指定した場合だけ、操作に応じた呼び出しを追う。

- 子の並び順は、動く順（開く → 描く → 操作する → 確定する、など）にする。
- イベントで呼ぶ関数も、項目にしてたどる。
- watch やライフサイクルも、ひとつの関数として項目にする（例：`Dialog.watch.value`、`Form.created`）。その中で呼ぶ store の関数などは、その項目の子にする。
- 親が子に関数を渡し（props の `onUpdate` など）、子がそれを呼んで親の関数が動く場合は、子の項目の下に親の関数を子項目として並べる。どの props で受け取った関数かをコメントで書く。
- 状態の変化で画面が描き直されることは、関数呼び出しとして入れ子にしない。どの値が変わり、どの表示が変わるかを、値を書き換えたコードのコメントで書く。

スクリーンショットを載せる場合だけ、[スクリーンショットの手順](screenshots.md) を読む。

### Vue の例

架空のアプリの、図書館の予約画面を題材にする。予約の編集ダイアログ（`ReservationDialog.vue`）が開いていて、受け取り方法が「配送」の予約が store（`reservation`）に入っている状態で、ダイアログが配送先の入力欄（`DeliveryForm.vue`）を描くまでをたどる。スクリーンショットは載せると答えた場合の例で、画像は架空のもの。

- <details>
  <summary><code>ReservationDialog.template</code><br>受け取り方法が配送なので、配送先の入力欄（DeliveryForm）を置く<br>（src/components/ReservationDialog.vue）</summary>

  編集のダイアログ。青で囲んだ受け取り方法の選択欄はダイアログ自身が描き、赤で囲んだ部分は受け取り方法で入れ替わる。

  <img src="images/library-app_reservation-dialog.png" width="400" alt="編集のダイアログ">

  ```pug
  //- 前提
  //- - 予約の編集ダイアログが開いている。
  //- - store（reservation）には、開いた予約が入っている（setReservation が入れる）。
  //-     state.reservation = {
  //-       bookTitle: 'はじめての園芸',
  //-       pickupMethod: 'delivery',   // 受け取り方法は配送
  //-       postalCode: '100-0001',
  //-       address: '',                // 住所はまだ入っていない
  //-     }

  Modal(v-model="visible")
    //- 受け取り方法の選択欄。今は「配送」が選ばれている
    RadioGroup(v-model="pickupMethod") ...
    //- 受け取り方法（pickupMethod）が配送なので、配送先の入力欄（DeliveryForm）を置く（↓ DeliveryForm.created、DeliveryForm.template）
    DeliveryForm(v-if="pickupMethod === 'delivery'")
    //- 窓口受け取りの案内（CounterNotice）。配送なので置かれない
    CounterNotice(v-else)
    Button(@click="save") 保存
  ```

  </details>

  - <details>
    <summary><code>DeliveryForm.created</code><br>描く前に、郵便番号から住所の候補を引くかを決める<br>（src/components/DeliveryForm.vue）</summary>

    ```js
    // テンプレートを描く前に呼ばれる
    created() {
      // 郵便番号（postalCode）はあるが住所（address）が空なので、住所の候補を引く
      if (this.reservation.postalCode && !this.reservation.address) {
        this.fetchAddressCandidates()
      }
    },
    ```

    住所の候補を引く処理（`fetchAddressCandidates`）は、サーバーへの問い合わせを待つ非同期の処理で、描画の過程からは外れるので追わない。

    </details>

  - <details>
    <summary><code>DeliveryForm.template</code><br>郵便番号・住所・配送料の欄を描く<br>（src/components/DeliveryForm.vue）</summary>

    画面では、編集のダイアログの画像の赤枠の部分。

    ```pug
    //- 郵便番号の入力欄。'100-0001' が出る
    Input(:model-value="reservation.postalCode" @on-change="onChangePostalCode")
    //- 住所の入力欄。住所が空なので、何も出ない
    Input(:model-value="reservation.address" ...)
    //- 郵便番号の先頭100は離島の番号一覧（REMOTE_AREA_PREFIXES）にないため、離島判定（isRemoteArea）はfalse。注意は出ない
    p.warning(v-if="isRemoteArea") ...
    //- 配送料の表示文（shippingFeeText）。「配送料：無料」が出る（↓ DeliveryForm.shippingFeeText）
    p {{ shippingFeeText }}
    ```

    </details>

    - <details>
      <summary><code>DeliveryForm.shippingFeeText</code><br>配送料の表示文を作る<br>（src/components/DeliveryForm.vue）</summary>

      ```js
      // 配送料の表示文を作る
      shippingFeeText() {
        // 離島なら配送料がかかる。今は離島ではないので通らない
        if (this.isRemoteArea) {
          return `配送料：${REMOTE_AREA_FEE}円`
        }
        // 離島でなければ無料  # => '配送料：無料'
        return '配送料：無料'
      },
      ```

      </details>


