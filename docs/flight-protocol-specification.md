# React Flight Protocol 仕様書

## 概要

Flight Protocol は React の Server Components 用バイナリ/テキストシリアライゼーション形式である。React 要素、Promise、その他様々な JavaScript 値をサーバーとクライアント間でシリアライズすることを可能にする。

本ドキュメントでは、`decodeReply` がクライアントからサーバーへの通信（例: Server Actions）に使用する **Reply Protocol** サブセットを規定する。

## トランスポート層

Flight Reply は **FormData** をトランスポートコンテナとして使用する:

```
FormData = { [key: FormDataKey]: FormDataValue }

FormDataKey    = Prefix? ChunkId Suffix?
Prefix         = <設定されたプレフィックス文字列、デフォルトは "">
ChunkId        = 10進整数
Suffix         = "_" 10進整数    (* FormData エントリ用 *)

FormDataValue  = JSON文字列 | Blob | File
```

ルート値は常にキー `"0"`（または `Prefix + "0"`）に格納される。

---

## 形式文法 (EBNF)

### 記法

```
(* EBNF 記法 *)
=          定義
|          選択
[ ... ]    省略可能
{ ... }    繰り返し（0回以上）
( ... )    グループ化
" ... "    終端記号（文字列）
'...'      終端記号（文字列）
(* ... *)  コメント
```

### 字句要素

```ebnf
16進数字       = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7"
               | "8" | "9" | "a" | "b" | "c" | "d" | "e" | "f" ;

16進整数       = 16進数字 { 16進数字 } ;

10進数字       = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;

10進整数       = 10進数字 { 10進数字 } ;

パスセグメント  = (* ":" を含まない任意の文字列 *) ;

参照パス       = パスセグメント { ":" パスセグメント } ;
```

### Flight 値の文法

```ebnf
Flight値       = JSON値 ;

JSON値         = JSON文字列
               | JSON数値
               | JSONオブジェクト
               | JSON配列
               | "true"
               | "false"
               | "null" ;

JSON文字列     = '"' { JSON文字 } '"' ;

JSONオブジェクト = "{" [ JSONメンバー { "," JSONメンバー } ] "}" ;

JSONメンバー   = JSON文字列 ":" JSON値 ;

JSON配列       = "[" [ JSON値 { "," JSON値 } ] "]" ;

(* 注: JSON文字列値は parseModelString によって処理され *)
(* Flight参照構文を含む場合がある *)
```

### Flight 参照の文法

JSON 文字列値が `$` で始まる場合、**Flight 参照** として解釈される:

```ebnf
Flight参照          = "$" 参照本体 ;

参照本体            = エスケープ参照
                    | Promise参照
                    | サーバー参照
                    | 一時参照
                    | Map参照
                    | Set参照
                    | FormData参照
                    | イテレータ参照
                    | Blob参照
                    | Date参照
                    | BigInt参照
                    | 特殊数値
                    | TypedArray参照
                    | ストリーム参照
                    | 非同期イテラブル参照
                    | アウトラインモデル参照 ;

(* エスケープされたドル記号 *)
エスケープ参照      = "$" 任意文字列 ;
                    (* 結果: "$" + 任意文字列 *)

(* Promise/Chunk 参照 *)
Promise参照         = "@" 16進整数 ;
                    (* 戻り値: 指定された ID の Chunk オブジェクト *)

(* サーバー関数参照 *)
サーバー参照        = "F" 16進整数 [ ":" 参照パス ] ;
                    (* 戻り値: サーバー関数バインディング *)

(* 一時参照マーカー *)
一時参照            = "T" ;
                    (* 戻り値: 不透明な一時参照 *)

(* Map 参照 *)
Map参照             = "Q" 16進整数 [ ":" 参照パス ] ;
                    (* 戻り値: Map オブジェクト *)

(* Set 参照 *)
Set参照             = "W" 16進整数 [ ":" 参照パス ] ;
                    (* 戻り値: Set オブジェクト *)

(* FormData 参照 *)
FormData参照        = "K" 16進整数 ;
                    (* 戻り値: FormData オブジェクト *)

(* イテレータ参照 *)
イテレータ参照      = "i" 16進整数 [ ":" 参照パス ] ;
                    (* 戻り値: イテレータ *)

(* Blob 参照 *)
Blob参照            = "B" 16進整数 ;
                    (* 戻り値: バッキング FormData からの Blob *)

(* Date 値 *)
Date参照            = "D" ISO日付文字列 ;
                    (* 戻り値: Date オブジェクト *)

(* BigInt 値 *)
BigInt参照          = "n" 10進文字列 ;
                    (* 戻り値: BigInt *)

(* 特殊数値 *)
特殊数値            = "I" "n" "f" "i" "n" "i" "t" "y"      (* Infinity *)
                    | "-" "I" "n" "f" "i" "n" "i" "t" "y"  (* -Infinity *)
                    | "-" "0"                               (* 負のゼロ *)
                    | "N" "a" "N"                           (* NaN *)
                    | "u" "n" "d" "e" "f" "i" "n" "e" "d" ; (* undefined *)

(* TypedArray 参照 *)
TypedArray参照      = TypedArrayタグ 16進整数 ;

TypedArrayタグ      = "A"   (* ArrayBuffer *)
                    | "O"   (* Int8Array *)
                    | "o"   (* Uint8Array *)
                    | "U"   (* Uint8ClampedArray *)
                    | "S"   (* Int16Array *)
                    | "s"   (* Uint16Array *)
                    | "L"   (* Int32Array *)
                    | "l"   (* Uint32Array *)
                    | "G"   (* Float32Array *)
                    | "g"   (* Float64Array *)
                    | "M"   (* BigInt64Array *)
                    | "m"   (* BigUint64Array *)
                    | "V" ; (* DataView *)

(* ストリーム参照 *)
ストリーム参照      = "R" 16進整数   (* ReadableStream *)
                    | "r" 16進整数 ; (* バイナリ ReadableStream *)

(* 非同期イテラブル参照 *)
非同期イテラブル参照 = "X" 16進整数   (* AsyncIterable *)
                     | "x" 16進整数 ; (* AsyncIterator、単発 *)

(* 汎用アウトラインモデル参照 *)
アウトラインモデル参照 = 16進整数 [ ":" 参照パス ] ;
                       (* 戻り値: パスでトラバースされた chunk[id] の値 *)
```

---

## 参照タイプ一覧

| プレフィックス | 名前 | 形式 | 説明 |
|---------------|------|------|------|
| `$$` | エスケープ | `$$<文字列>` | `$` に続く文字列リテラル |
| `$@` | Promise | `$@<16進>` | chunk への参照（Promise風） |
| `$F` | サーバー参照 | `$F<16進>` | サーバー関数参照 |
| `$T` | 一時参照 | `$T` | 不透明な一時参照 |
| `$Q` | Map | `$Q<16進>` | Map オブジェクト参照 |
| `$W` | Set | `$W<16進>` | Set オブジェクト参照 |
| `$K` | FormData | `$K<16進>` | FormData オブジェクト参照 |
| `$i` | イテレータ | `$i<16進>` | イテレータ参照 |
| `$B` | Blob | `$B<16進>` | Blob 参照 |
| `$D` | Date | `$D<ISO形式>` | Date 値 |
| `$n` | BigInt | `$n<10進>` | BigInt 値 |
| `$I` | Infinity | `$Infinity` | 正の無限大 |
| `$-` | 負の特殊値 | `$-Infinity` / `$-0` | 負の無限大または負のゼロ |
| `$N` | NaN | `$NaN` | 非数 |
| `$u` | Undefined | `$undefined` | undefined 値 |
| `$A` | ArrayBuffer | `$A<16進>` | ArrayBuffer 参照 |
| `$O` | Int8Array | `$O<16進>` | Int8Array 参照 |
| `$o` | Uint8Array | `$o<16進>` | Uint8Array 参照 |
| `$U` | Uint8Clamped | `$U<16進>` | Uint8ClampedArray 参照 |
| `$S` | Int16Array | `$S<16進>` | Int16Array 参照 |
| `$s` | Uint16Array | `$s<16進>` | Uint16Array 参照 |
| `$L` | Int32Array | `$L<16進>` | Int32Array 参照 |
| `$l` | Uint32Array | `$l<16進>` | Uint32Array 参照 |
| `$G` | Float32Array | `$G<16進>` | Float32Array 参照 |
| `$g` | Float64Array | `$g<16進>` | Float64Array 参照 |
| `$M` | BigInt64 | `$M<16進>` | BigInt64Array 参照 |
| `$m` | BigUint64 | `$m<16進>` | BigUint64Array 参照 |
| `$V` | DataView | `$V<16進>` | DataView 参照 |
| `$R` | ストリーム | `$R<16進>` | ReadableStream 参照 |
| `$r` | バイナリストリーム | `$r<16進>` | バイナリ ReadableStream |
| `$X` | AsyncIterable | `$X<16進>` | AsyncIterable 参照 |
| `$x` | AsyncIterator | `$x<16進>` | AsyncIterator（単発） |
| `$<16進>` | アウトライン | `$<16進>[:<パス>]` | オプションのパス付きアウトラインモデル |

---

## パストラバーサルのセマンティクス

参照にはコロン区切りのパスを含めて、ネストされたプロパティにアクセスできる:

```
$<id>:<prop1>:<prop2>:...:<propN>
```

### 解決アルゴリズム

```
function resolvePath(chunkValue, path):
    value = chunkValue
    for segment in path[1:]:  // 最初の要素（chunk ID）をスキップ
        value = value[segment]
    return value
```

### 例

```javascript
// Chunk 0 の内容: { "user": { "name": "Alice", "age": 30 } }
// 参照: "$0:user:name"

// 解決手順:
// 1. chunk 0 の値を取得: { user: { name: "Alice", age: 30 } }
// 2. .user にアクセス: { name: "Alice", age: 30 }
// 3. .name にアクセス: "Alice"
// 結果: "Alice"
```

---

## Chunk の状態

Chunk（バッキングストアエントリ）は内部状態を持つ:

```ebnf
Chunk状態 = "pending"        (* データ待ち *)
          | "blocked"        (* 依存関係待ち *)
          | "cyclic"         (* 循環参照検出 *)
          | "resolved_model" (* 生の JSON 文字列が利用可能 *)
          | "fulfilled"      (* 完全に初期化済み *)
          | "rejected" ;     (* エラー発生 *)
```

### 状態遷移

```
              ┌─────────────────────────────────────────┐
              │                                         │
              ▼                                         │
         ┌─────────┐                                    │
         │ pending │ ─────┬──────────────────────────┬──┘
         └─────────┘      │                          │
              │           │                          │
              ▼           ▼                          │
    ┌──────────────┐  ┌─────────┐                    │
    │resolved_model│  │ blocked │ ───────────────────┤
    └──────────────┘  └─────────┘                    │
              │           │                          │
              ▼           │                          │
         ┌─────────┐      │                          │
         │ cyclic  │ ◄────┘                          │
         └─────────┘                                 │
              │                                      │
              ├──────────────────┐                   │
              ▼                  ▼                   │
         ┌───────────┐    ┌──────────┐               │
         │ fulfilled │    │ rejected │ ◄─────────────┘
         └───────────┘    └──────────┘
```

---

## FormData レイアウト例

### 単純なオブジェクト

```javascript
// 値: { name: "Alice", age: 30 }
FormData:
  "0" = '{"name":"Alice","age":30}'
```

### Promise 参照を含む場合

```javascript
// 値: { data: Promise<{value: 42}> }
FormData:
  "0" = '{"data":"$@1"}'
  "1" = '{"value":42}'
```

### Blob を含む場合

```javascript
// 値: { file: Blob }
FormData:
  "0" = '{"file":"$B1"}'
  "1" = <Blob データ>
```

### Map を含む場合

```javascript
// 値: new Map([["key", "value"]])
FormData:
  "0" = '"$Q1"'
  "1" = '[["key","value"]]'
```

### 複雑なネスト構造

```javascript
// 値: { users: [{ name: "Alice" }], meta: { count: 1 } }
FormData:
  "0" = '{"users":"$1","meta":"$2"}'
  "1" = '[{"name":"Alice"}]'
  "2" = '{"count":1}'
```

---

## 循環参照の処理

プロトコルはアウトラインモデル機構を通じて循環参照をサポートする:

```javascript
// 自己参照を持つオブジェクト
const obj = { name: "root" };
obj.self = obj;

// エンコード結果:
FormData:
  "0" = '{"name":"root","self":"$0"}'
  //                           ^^^^ 自分自身を参照
```

解決時は CYCLIC 状態を使用して、初期化中のサイクルを検出・処理する。

---

## セキュリティ上の考慮事項

### 危険なプロパティアクセス

パストラバーサル機構は以下を含む任意のプロパティにアクセスできる:

- `constructor` - コンストラクタ関数へのアクセス
- `__proto__` - プロトタイプチェーンへのアクセス
- `prototype` - コンストラクタのプロトタイプ

**推奨事項**: 実装はパスセグメントをブロックリストに対して検証すべきである。

### Thenable インジェクション

関数に解決される `then` プロパティを持つオブジェクトは "thenable" となり、Promise 操作中に `.then()` が呼び出される。

**推奨事項**: メソッドを呼び出す前に、デシリアライズされたオブジェクトが本物の内部型であることを検証する。

### 状態の模倣

chunk の状態が文字列（`"resolved_model"` など）であるため、攻撃者は内部状態チェックに一致するオブジェクトを作成できる。

**推奨事項**: 内部状態定数には Symbol を使用する。

---

## 実装上の注意事項

### パース順序

1. FormData エントリを JSON としてパース
2. `parseModelString` を通じて文字列値を再帰的に復元
3. 他の chunk への参照を解決（遅延パースをトリガーする場合がある）
4. 状態管理を通じて循環参照を処理

### 型変換

- 16進 ID は `parseInt(str, 16)` でパース
- Date は ISO 文字列に対して `Date.parse()` を使用
- BigInt は `BigInt()` コンストラクタを使用

### エラー処理

- 無効な参照はエラーをスロー
- 欠落した chunk は pending な Promise を作成
- パースエラーは chunk を rejected 状態に遷移させる

---

## バージョン履歴

| バージョン | 日付 | 変更内容 |
|-----------|------|----------|
| 1.0 | 2024 | React ソースコード分析に基づく初期仕様 |

---

## 参考資料

- ソース: `packages/react-server/src/ReactFlightReplyServer.js`
- クライアントエンコーダ: `packages/react-client/src/ReactFlightReplyClient.js`
- 関連: React Server Components RFC

---

## 付録 A: プレフィックス完全一覧表

```
文字      | 16進  | 型                | ID有り | パス有り
----------|-------|-------------------|--------|----------
    $     | 0x24  | エスケープ         | No     | No
    @     | 0x40  | Promise           | Yes    | No
    A     | 0x41  | ArrayBuffer       | Yes    | No
    B     | 0x42  | Blob              | Yes    | No
    D     | 0x44  | Date              | No*    | No
    F     | 0x46  | サーバー参照       | Yes    | Yes
    G     | 0x47  | Float32Array      | Yes    | No
    I     | 0x49  | Infinity          | No     | No
    K     | 0x4B  | FormData          | Yes    | No
    L     | 0x4C  | Int32Array        | Yes    | No
    M     | 0x4D  | BigInt64Array     | Yes    | No
    N     | 0x4E  | NaN               | No     | No
    O     | 0x4F  | Int8Array         | Yes    | No
    Q     | 0x51  | Map               | Yes    | Yes
    R     | 0x52  | ReadableStream    | Yes    | No
    S     | 0x53  | Int16Array        | Yes    | No
    T     | 0x54  | 一時参照           | No     | No
    U     | 0x55  | Uint8ClampedArray | Yes    | No
    V     | 0x56  | DataView          | Yes    | No
    W     | 0x57  | Set               | Yes    | Yes
    X     | 0x58  | AsyncIterable     | Yes    | No
    g     | 0x67  | Float64Array      | Yes    | No
    i     | 0x69  | イテレータ         | Yes    | Yes
    l     | 0x6C  | Uint32Array       | Yes    | No
    m     | 0x6D  | BigUint64Array    | Yes    | No
    n     | 0x6E  | BigInt            | No*    | No
    o     | 0x6F  | Uint8Array        | Yes    | No
    r     | 0x72  | バイナリストリーム  | Yes    | No
    s     | 0x73  | Uint16Array       | Yes    | No
    u     | 0x75  | undefined         | No     | No
    x     | 0x78  | AsyncIterator     | Yes    | No
    -     | 0x2D  | -Infinity/-0      | No     | No
  0-9,a-f |       | アウトラインモデル  | Yes    | Yes

* Date と BigInt は ID の代わりにインライン値を持つ
```

## 付録 B: 構文図（Railroad Diagram）

### Flight参照

```
         ┌──────────────────────────────────────────────────────────┐
         │                                                          │
    ─────┼─► "$" ──┬──► "$" ──► <文字列> ────────────────────────┬─┼───►
         │        │                                               │ │
         │        ├──► "@" ──► <16進> ───────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "F" ──► <16進> ──┬───────────────────────┬┤ │
         │        │                     └──► ":" ──► <パス> ────┘│ │
         │        │                                               │ │
         │        ├──► "T" ──────────────────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "Q" ──► <16進> ──┬───────────────────────┬┤ │
         │        │                     └──► ":" ──► <パス> ────┘│ │
         │        │                                               │ │
         │        ├──► "W" ──► <16進> ──┬───────────────────────┬┤ │
         │        │                     └──► ":" ──► <パス> ────┘│ │
         │        │                                               │ │
         │        ├──► "K" ──► <16進> ───────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "i" ──► <16進> ──┬───────────────────────┬┤ │
         │        │                     └──► ":" ──► <パス> ────┘│ │
         │        │                                               │ │
         │        ├──► "B" ──► <16進> ───────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "D" ──► <ISO日付> ────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "n" ──► <10進> ───────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "I" ──► "nfinity" ────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "-" ──┬──► "Infinity" ──────────────────┬─┤ │
         │        │          └──► "0" ─────────────────────────┘ │ │
         │        │                                               │ │
         │        ├──► "N" ──► "aN" ─────────────────────────────┤ │
         │        │                                               │ │
         │        ├──► "u" ──► "ndefined" ───────────────────────┤ │
         │        │                                               │ │
         │        ├──► <TypedArrayタグ> ──► <16進> ──────────────┤ │
         │        │                                               │ │
         │        ├──► "R" ──► <16進> ───────────────────────────┤ │
         │        ├──► "r" ──► <16進> ───────────────────────────┤ │
         │        ├──► "X" ──► <16進> ───────────────────────────┤ │
         │        ├──► "x" ──► <16進> ───────────────────────────┤ │
         │        │                                               │ │
         │        └──► <16進> ──┬───────────────────────────────┬┤ │
         │                      └──► ":" ──► <パス> ────────────┘│ │
         │                                                        │ │
         └────────────────────────────────────────────────────────┘
```
