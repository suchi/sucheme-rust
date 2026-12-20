# 出発点の現状(Rust の実装)

この文書は、引き上げを始める時点のこの実装の状態を、目標水準(`../common/goal.md`)と CLI の約束(`../common/cli-contract.md`)に照らして書く。計画のセッションが、コードを開き直さずに、足りないものと生かせるものを把握するための文書である。基準の中身と推奨する設計は共通の文書が正であり、ここでは繰り返さない。

コードの引用は、リポジトリのルートからの相対パスと行番号で示す。「確かめた」と書いたものは、ビルドした実行ファイルで実際に走らせた結果である。それ以外はコードを読んでの判断で、推測は推測と書く。

## 1. 調べた版と依存

| 項目 | 値 |
| --- | --- |
| コミット | `abf9caf7b558c975f1e7fe95224c10c7761079db`(2026-11-23、`main`) |
| パッケージの版 | `0.1.0`(`Cargo.toml:3`)。タグとリリースはない |
| edition | 2021(`Cargo.toml:4`)。`rust-version`(必要な最低の版)の指定はない |
| ツールチェーン | リポジトリは固定していない(`rust-toolchain.toml` がない)。CI は `dtolnay/rust-toolchain@stable` で、その日の stable を使う。この文書の測定は rustc 1.97.0、cargo 1.97.0 で行った |
| ロックファイル | `Cargo.lock`(形式 version 4、パッケージ 204 件) |
| 実行ファイルの名前 | `sucheme-rust`(`Cargo.toml:9-11` の `[[bin]]`)。CLI の約束の `sucheme` ではない |

直接の依存(`Cargo.toml:19-27`。版は `Cargo.lock` の値):

| 依存 | 版 | 用途 |
| --- | --- | --- |
| `actix-web` | 4.13.0 | `--web` の HTTP サーバ(`src/web.rs`) |
| `actix-files` | 0.6.10 | Web UI の静的ファイルの配信 |
| `serde`、`serde_json` | 1.0.228、1.0.149 | Web の API の要求と応答の JSON |
| `rustyline` | 14.0.0 | REPL の行の編集と履歴(`src/repl.rs`) |
| `anyhow` | 1.0.102 | `main` の誤りの受け渡し |
| `thiserror` | 2.0.18 | `SchemeError` の導出(`src/types.rs:11`) |
| `inkwell`(任意) | 0.4.0 | feature `llvm-backend` のときだけ。整数の式の LLVM 17 JIT(`src/codegen.rs`)。システムに `llvm-17-dev` が要る |

依存の大半(204 件のほとんど)は、Web UI のための `actix-web` の推移的な依存である。Scheme の処理系の中核(読み取り、評価、組み込みの手続き)は、`thiserror` 以外の依存を使っていない。多倍長整数や有理数の依存はない。

## 2. 出発点の測定(ベースライン)

キットの受け入れテストを、`--no-prelude`(import 宣言を前に足さない形)で走らせた結果である。前置きつきの通常の形では、この実装は `import` を未束縛の変数として扱って止まるため(`Error: Unbound variable: import`)、合格は 0 件だった。

| 基準 | 合格 | 全体 | 基準を満たすか |
| --- | --- | --- | --- |
| 受け入れプローブ(`kind: check`) | 34 | 94 | 満たさない |
| 必須識別子 | 419 | 557 | 満たさない |
| 準拠テスト(r7rs)の節 | 0 | 18 | 満たさない(記録されたテストも 0 件) |

実行ファイルは、作業用の複製で `cargo build --release` したもの(`target/release/sucheme-rust`)である。

### 2.1 失敗したプローブ(分類ごと)

| 分類 | 合格/判定あり | 失敗したプローブと、最初の誤り |
| --- | --- | --- |
| continuation | 1/6 | `call-cc-alias`、`escape`、`reentry`(誤った値)、`dynamic-wind-escape`、`dynamic-wind-reentry`(`dynamic-wind` が未束縛) |
| core | 15/18 | `delay-force`(メモ化されず `(2 2)`)、`eval-r5rs`(`eval` が未束縛)、`shadow-syntax-keyword`(誤った値) |
| macro | 0/12 | 全件。`syntax-rules` の展開がない(`Arity error: expected 0 args` か未束縛の変数) |
| numeric | 3/12 | `bignum`、`bignum-division`(黙った桁あふれ)、`complex`、`floor-truncate`、`nan-inf`、`r7rs-integer-ops`(未束縛)、`exactness-prefix`(`#e1.5` を読めない)、`rational`(`1/3` がシンボル)、`string-conversion`(誤った値) |
| r7rs | 6/21 | `case-lambda`、`cond-expand`、`define-record-type`、`define-values`、`error-object`、`eval-environment`、`import`、`list-procedures`、`vector-procedures`(未束縛)、`guard-raise`、`guard-reraise`、`parameterize`、`raise-continuable`(誤った値)、`delay-force`(スタックあふれで異常終了)、`write-cyclic`(メモリの上限で停止) |
| robustness | 2/7 | `deep-recursion-10k`、`-100k`、`-1m`、`equal-long-list`、`map-large`(すべてスタックあふれで異常終了) |
| string | 1/10 | `bytevectors`、`case-folding`、`map-for-each`、`read-char`、`read-line`、`string-ports`(未束縛)、`char-names`(`#\alarm` を読めない)、`unicode`(`#\ä` を読めない)、`escapes`(`\x41;` を読めない) |
| tco | 6/8 | `apply`、`cond-and-or-case`(スタックあふれで異常終了) |

`ops` の分類(6件)は `kind: observe` で判定しない。6件とも、誤りを標準エラーに `Error: ...` と書いたうえで、終了コード 0 で終わった(CLI の約束は 1)。

### 2.2 欠けている識別子(ライブラリごと)

| ライブラリ | 使える/全体 | 欠けているものの主なもの |
| --- | --- | --- |
| base | 162/238 | `call/cc`、`call-with-current-continuation`、`map`、`for-each`、`dynamic-wind`、`define-syntax`、`syntax-rules`、`let-syntax`、`guard`、`parameterize`、`define-record-type`、`define-values`、`let-values`、`cond-expand`、`features`、`error-object?` ほか、バイトベクタの全手続き、文字列ポート、`numerator`、`denominator`、`exact-integer?`、`square`、`string-map`、`vector-map`、`symbol=?`、`...`、`_` |
| r5rs | 193/222 | `call-with-current-continuation`、`map`、`for-each`、`dynamic-wind`、`eval`、`define-syntax`、`syntax-rules`、環境の手続き、複素数の手続き、`read`、ファイルの手続き |
| complex | 0/6 | 全部 |
| file | 2/10 | `call-with-input-file`、`with-output-to-file`、`file-exists?`、`delete-file` など |
| process-context | 1/5 | `command-line`、`emergency-exit`、`get-environment-variable(s)` |
| char | 19/22 | `char-foldcase`、`string-foldcase`、`digit-value` |
| inexact | 9/12 | `finite?`、`infinite?`、`nan?` |
| write | 2/4 | `write-shared`、`write-simple` |
| eval、case-lambda、load、read、repl | 0 | 全部 |
| time | 2/3 | `current-second` |
| cxr、lazy | 全部 | なし |

`call/cc`、`map`、`for-each`、`apply` などが「欠けている」と判定されるのは、これらが手続きでなく評価器の特殊形式として実装されていて、`(procedure? map)` が未束縛の誤りになるからである(4章の「評価器」)。`lazy` の5件は判定を通るが、`delay` はメモ化されない(5章)。

### 2.3 準拠テスト(r7rs)の節ごとの状態

18節すべてが `incomplete`(最後まで走らない)で、記録されたテストは 0 件である。最初の誤りは2種類に分かれる。

| 節 | 最初の誤り |
| --- | --- |
| 4.1、4.2、4.3、5、6.1、6.3、6.4、6.5、6.8、6.10、6.11、6.12、6.14 | `Eval error: improper list: (test-begin . name)` |
| 6.2 | `Lexer error: Unknown # token: #e1e10` |
| 6.6 | `Lexer error: Unknown character name: Λ` |
| 6.7 | `Lexer error: Unknown character name: x1F700` |
| 6.9、6.13 | `Lexer error: Unknown # token: #u8` |

原因:

- 実行スクリプトが前に足す `(define (test-begin . name) #f)` を評価できない。`define` の短縮形で仮引数が非真正のリストのとき、`src/eval.rs:228` が名前と仮引数を `to_vec()` で真正のリストに変えようとして誤りになる(`lambda` の側は非真正の仮引数を受け付ける)。

```rust
// src/eval.rs:226-228
Val::Pair(_) => {
    // (define (name params...) body...)
    let name_and_params = items[0].to_vec()?;
```

- 5つの節は、評価の前の字句の解析で止まる。ファイル全体を先に字句と構文に分けてから評価するので(`src/eval.rs:18-25`)、ファイルのどこかに読めない字句があると、1つの式も評価されない。`#e`、`#u8`、`#\x` の16進、非 ASCII の1文字の文字名が読めない(4章の「数値塔」と「文字列」)。
- 上の `define` を直しても、次に `syntax-rules` で止まる。実行スクリプトの `test` は `define-syntax` と `syntax-rules` で定義されているが、この実装には展開器がない。`test-begin` を `lambda` の形に書き換えた前置きで確かめたところ、最初の `(test 2 (+ 1 1))` で `Arity error: expected 0 args, got 2` になった。r7rs の節を1つでも通すには、少なくとも `define` の非真正の仮引数、`syntax-rules`、`call/cc` の脱出、`with-exception-handler` が条件オブジェクトをそのまま渡すこと、の4つが要る。

### 2.4 ベンチマーク

`bench` を1回(`--repeat` の既定の5回)走らせた結果である。7本すべてが正しい出力を出した。時間はこのセッションの環境での中央値で、計画の基準値はフェイズ0で CI の環境で取り直す。

| プログラム | 中央値(秒) |
| --- | --- |
| `fib` | 0.287 |
| `list` | 0.659 |
| `loop` | 1.459 |
| `sieve` | 1.282 |
| `startup` | 0.003 |
| `string` | 1.767 |
| `tak` | 0.107 |

## 3. 構造

| パス | 行数 | 中身 |
| --- | --- | --- |
| `src/main.rs` | 290 | CLI の引数の解析、標準ライブラリの読み込み、ファイルの実行、REPL と Web の起動 |
| `src/types.rs` | 396 | 値 `Val`、手続き `Proc`、環境 `Env`、誤り `SchemeError`、印字(`display_val`) |
| `src/lexer.rs` | 354 | 字句の解析。ソース全体を `Vec<char>` にしてトークンの列にする |
| `src/parser.rs` | 183 | トークンの列を `Val` のデータにする(再帰下降) |
| `src/eval.rs` | 1365 | 評価器。1つの `eval` 関数の中の大きな `match` に、37の特殊形式の名前を並べる |
| `src/builtins.rs` | 2173 | 組み込みの手続き(`def!` で 176 件の登録と、`c[ad]+r` の生成) |
| `src/repl.rs` | 203 | rustyline の REPL、継続行の判定、`stdlib.scm` の読み込み |
| `src/web.rs` | 103 | actix-web の `/api/eval` |
| `src/codegen.rs` | 487 | feature `llvm-backend` のときだけの JIT |
| `scheme/stdlib.scm` | 620 | Scheme で書いた補助の手続きとマクロ(ただし実際には途中までしか読み込まれない。5章) |

処理の流れ:

```mermaid
graph LR
    A[ソースの文字列] --> B["lexer::tokenize<br/>全体を Vec&lt;char&gt; に"]
    B --> C["parser::parse<br/>Vec&lt;Val&gt;"]
    C --> D["eval::eval<br/>ホストの再帰で木を辿る"]
    D --> E["builtins<br/>print! で直接書く"]
    D --> F["Env<br/>HashMap の鎖"]
    D --> G[結果の Val]
    G --> H["main / repl / web<br/>write_val で印字"]
```

展開の段はない。特殊形式は評価のたびにデータの形のまま解釈する。`eval_str`(`src/eval.rs:18-25`)が、ソースの文字列を受け取って最後の値を返す唯一の入口で、ファイルの実行、REPL、Web の3つがこれを呼ぶ。

## 4. 目標水準の項目ごとの状態

### 4.1 評価器と末尾呼び出し

ホストの再帰で抽象構文木を辿る評価器である。`eval` の `loop` で式と環境を差し替えて `continue` する形の末尾呼び出しを、一部の位置にだけ入れている(`docs/adr/ADR-002-tco-trampoline.md`)。

```rust
// src/eval.rs:762-768(手続きの本体の最後の式)
for b in &body[..body.len() - 1] {
    eval(b.clone(), &call_env)?;
}
// TCO: update expr and env
expr = body.last().unwrap().clone();
env = call_env;
continue;
```

- 末尾の位置として扱うもの: `if`、`and`、`or`、`when`、`unless`、`begin`、`let`、`let*`、`letrec`、手続きの本体。
- 扱わないもの: `cond`(`src/eval.rs:124` で節の最後の式をホストの再帰で評価して `return`)、`case`(`eval_case`)、`do` の結果、`apply`、`call/cc`、`call-with-values`、`=>` の節、名前付き `let` の最初の呼び出し(`src/eval.rs:406` で非末尾の `apply` を呼ぶ)。確かめた入力: `(define (g n) (cond ((= n 0) 'ok) (else (g (- n 1))))) (g 100000)` はスタックあふれで異常終了(終了コード 134)した。`and` の中の `if` で同じ反復をすると `ok` になった。
- 引数の評価、`map`、`for-each`、`apply` の中の呼び出しはすべてホストの再帰である。非末尾の再帰は、スタック 8 MiB で 2000 段は通り、4000 段で異常終了した(確かめた)。基準は100万段である。
- `map`、`for-each`、`filter`、`fold`、`apply`、`values`、`call-with-values`、`call/cc`、`with-exception-handler` などが、手続きでなく特殊形式である(`src/eval.rs:581-675`)。値として渡せず(`(procedure? map)` は未束縛)、同名の局所変数で隠せない。
- 評価を歩数で区切る仕組みはない。

基準との差: architecture.md 1章の「継続を明示的なデータにする機械」とは形が根本から違う。末尾呼び出し、再入できる継続、100万段の再帰、歩数での区切りの4つは、いまの形の延長では満たせない。

### 4.2 継続と `dynamic-wind`

`call/cc` は、引数の手続きに `Proc::Continuation` という中身のない印を渡すだけである。

```rust
// src/eval.rs:609-620
"call-with-current-continuation" | "call/cc" => {
    // Simplified call/cc - only supports escape continuations
    ...
    let escape = Val::Proc(Proc::Continuation);
    return apply(proc, vec![escape], &env);
```

```rust
// src/eval.rs:770-773
Val::Proc(Proc::Continuation) => {
    // Escape continuation - return the value
    return Ok(args.into_iter().next().unwrap_or(Val::Void));
}
```

継続を呼ぶと、その呼び出しの式の値として引数を返すだけで、制御は移らない。脱出もできない。確かめた入力: `(+ 1 (call/cc (lambda (k) (+ 10 (k 1)))))` は `2` でなく `12`。`(call/cc (lambda (k) (k 42) 100))` は `42` でなく `100`(リポジトリの `docs/R5RS-COMPLIANCE.md` はこの例を `42` と書いている)。`dynamic-wind` は存在しない。

基準との差: 脱出、再入、`dynamic-wind` の全部が要る。生かせる部品はない。

### 4.3 例外

誤りは Rust の `Result<Val, SchemeError>` で返す。`SchemeError` は文字列を持つ7種の列挙である(`src/types.rs:11-27`)。条件オブジェクトはなく、`raise` は値を文字列にして誤りにする。

```rust
// src/builtins.rs:1966-1971
fn builtin_raise(args: &[Val]) -> SchemeResult {
    ...
    Err(SchemeError::Eval(format!("{}", args[0])))
}
```

- `guard`(`src/eval.rs:1207-1272`)と `with-exception-handler`(`src/eval.rs:655-672`)は、誤りを `e.to_string()` の文字列にしてハンドラに渡す。`(guard (e (#t (list 'caught e))) (raise 'sym))` は `(caught "Eval error: sym")` になった(確かめた)。`(raise 42)` の 42 はハンドラに届かない。
- `raise-continuable` は `raise` と同じ関数である(`src/builtins.rs:212-213`)。`with-exception-handler` はハンドラの戻り値を、`raise` を呼んだ地点でなく `with-exception-handler` の式全体の値にする。
- 処理系が上げる誤り(`(car 5)` など)は `guard` で捕まえられる(プローブ `guard-primitive-error` は合格)。生かせるのは、組み込みの手続きが失敗を値として返す形である。
- `error-object?`、`error-object-message`、`error-object-irritants`、`read-error?`、`file-error?` はない。

### 4.4 値の表現

```rust
// src/types.rs:33-60
pub enum Val {
    Int(i64), Float(f64), Bool(bool), Char(char),
    Str(Rc<RefCell<String>>), Symbol(Rc<str>),
    Pair(Rc<RefCell<(Val, Val)>>), Nil,
    Vector(Rc<RefCell<Vec<Val>>>), Proc(Proc), Port(Port), Void, Eof,
}
```

- 閉じた直和型で、`match` の網羅性をコンパイラが検査する。この形は目標の設計にそのまま合う。
- 足りない種類: 多倍長整数、有理数、バイトベクタ、レコード、promise、多値、条件オブジェクト、パラメータ、環境、マクロ。いまは promise とパラメータと `syntax-rules` を、0引数の `Proc::Lambda` で代用している(`src/eval.rs:534-539`、`src/eval.rs:281-286`、`src/builtins.rs:2047-2055`)。多値は値のリストで代用しているので、`(list (values 1 2))` が `((1 2))` になる(確かめた)。
- 組み込みの手続きは `fn(&[Val]) -> SchemeResult` の関数ポインタ(`src/types.rs:66-69`)で、状態を捕まえられない。そのため `make-parameter` や `c[ad]+r` は Scheme の lambda を組み立てて代用している。
- メモリは `Rc` の参照の数え上げだけで、循環を回収しない。環境 `Env` は `HashMap<String, Val>` と親への `Rc` を持ち(`src/types.rs:101-104`)、クロージャは環境への `Rc` を持つので、局所で定義した手続きは必ず循環になる。名前付き `let` は呼ぶたびに循環を作る(`src/eval.rs:399-405`)。確かめた入力: 名前付き `let` を含む手続きを10万回呼ぶと最大常駐メモリが約 100 MB、100万回で約 958 MB になった(名前付き `let` を含まない同じ反復は約 13 MB のまま)。
- リテラルの変更不可の印はない。`(let ((x '(1 2))) (set-car! x 9) x)` は `(9 2)` になった(確かめた)。
- 変数の解決は、評価のたびに環境の鎖を `String` の鍵で引く。展開の時点の解決はない。
- `eqv?` は不正確な数を `==` で比べるので `(eqv? 0.0 -0.0)` が `#t` になる(`src/builtins.rs:1276-1283`、確かめた)。

### 4.5 数値塔

正確な整数は `i64`、不正確な数は `f64` だけである。有理数と多倍長整数はない。

- 黙った桁あふれ: `+` と `*` は `wrapping_add`、`wrapping_mul` で明示的に折り返す(`src/builtins.rs:307`、`src/builtins.rs:369`)。`expt` も折り返す。詳細と確かめた結果は5章。
- `-` と `/` は、すべての引数を `f64` に変えて計算してから `i64` に戻す(`src/builtins.rs:347-358`、`src/builtins.rs:405-420`)。2^53 を超える整数で誤った値になる。`(/ 1 3)` は有理数でなく `0.3333333333333333` になる。
- `exact` と `inexact` の登録が逆になっている。

```rust
// src/builtins.rs:40-41
def!("exact", builtin_exact_to_inexact); // alias
def!("inexact", builtin_inexact_to_exact); // alias
```

`(exact 2.5)` は `2.5`、`(exact (floor 2.5))` は `2.0`、`(inexact 1)` は `1` になった(確かめた)。

- 数の読み取りは、Rust の `str::parse::<i64>` と `str::parse::<f64>` をそのまま使う(`src/lexer.rs:222-260`)。`parse::<f64>` は `inf` などを数として受け付けるので、`(define inf 1)` が `define: invalid form` になった(確かめた)。`#e`、`#i`、分数 `1/3` は読めない(`1/3` はシンボルになる)。
- 混ざった比較は `f64` に寄せる(`src/types.rs:386-387`、`src/builtins.rs:1244-1245`)。`(= 9007199254740993 9007199254740992.0)` は `#t` になった(基準は `#f`)。
- 不正確な数の印字は、Rust の `{}`(`Display`)の結果に `.0` を足す(`src/types.rs:274-280`)。`Display` は指数の形を使わないので、`1e21` は `1000000000000000000000.0`、`1e300` は 301 桁になる。
- 生かせるもの: `floor/`、`truncate/` の系統(`src/builtins.rs` の登録 54-59 行)は、整数の範囲では動く(プローブ `integer-division` は合格)。

### 4.6 文字列と Unicode

- 文字は Rust の `char`(Unicode のスカラ値)で、文字列は `String`(UTF-8)である。基本多言語面の外の文字も1文字に数える(`(string-length "😀")` は 1、確かめた)。
- `string-ref` は先頭から `chars().nth(k)` で数え(`src/builtins.rs:1328-1329`)、`string-set!` は文字列全体を `Vec<char>` にして作り直す(`src/builtins.rs:1341-1348`)。どちらも長さに比例する時間で、文字列を添字で走査するループは長さの2乗になる。
- 文字の読み取り: 文字名は8種と独自の別名を読むが、`alarm` がない(`src/lexer.rs:276-286`)。`#\x41` の16進を読まない。1文字の判定がバイト数(`name.len() == 1`、`src/lexer.rs:288`)なので、`#\ä` や `#\Λ` のような非 ASCII の1文字を読めない。区切りの判定で `#\(` と `#\)` も読めない(確かめた)。
- 文字列の `\x41;` を読まない(`\x` を `x` として残す。`src/lexer.rs:137-147`)。
- シンボルを読むときに小文字に畳み込む(`src/lexer.rs:212` の `tok.to_lowercase()`)。R7RS は大文字と小文字を区別するので、`'Hello` は `Hello` が正しいが、`hello` になった(確かめた)。
- 大文字と小文字の変換は Rust の `to_uppercase` 系を使う。`char-foldcase`、`string-foldcase`、`digit-value` はない。
- 生かせるもの: `char` がスカラ値であること(サロゲートを `char` として作れない)、`integer->char` がサロゲートを誤りにすること(確かめた)。

### 4.7 マクロと衛生性

展開器がない。`syntax-rules` は、その式を本体に持つ0引数の lambda を返すだけで、`define-syntax` はそれを普通の変数に束縛する。

```rust
// src/eval.rs:279-286
"syntax-rules" => {
    // Store as a special syntax-rules value
    return Ok(Val::Proc(Proc::Lambda {
        params: LambdaParams::Fixed(vec![]),
        body: vec![expr.clone()],
        ...
```

マクロを使うと、手続きの呼び出しとして `Arity error: expected 0 args` になる。`let-syntax` と `letrec-syntax` は `let` と同じ扱いである(`src/eval.rs:288-321`)。特殊形式の名前は、環境を見る前に綴りで判定するので(`src/eval.rs:64-65`)、`if` を局所変数にしても特殊形式のままになり、`else` は大域の変数として `#t` に束縛してある(`src/builtins.rs:228`)。生かせる部品はない。

### 4.8 ライブラリと `import`

`define-library`、`import`、`cond-expand`、`features` はない。大域の環境は処理系に1つである。`include` と `load` は、パスをそのまま `std::fs::read_to_string` で読み、同じ環境で評価する(`src/eval.rs:694-732`)。

標準の手続きの一部は `scheme/stdlib.scm` に Scheme で書いてあるが、次の理由で実際にはほとんど読み込まれない(5章)。

### 4.9 ポートと入出力

- ポートは `StdIn`、`StdOut`、`StdErr` の3つの印だけである(`src/types.rs:93-97`)。`display`、`write` はポートの引数を受け取るが無視し、常に `print!` で標準出力に書く(`src/builtins.rs:1797-1806`)。`(display "x" (current-error-port))` は標準出力に出た(確かめた)。
- `open-input-file` と `open-output-file` は「未実装」の誤りを返すだけである(`src/builtins.rs:1887-1899`)。文字列ポート、バイナリポートはない。
- `read-char` は標準入力から1バイトを読んで文字にする(`src/builtins.rs:1842-` 以降)。UTF-8 の多バイト文字を1文字として読まない。
- 標準出力は Rust の `Stdout`(内部は `LineWriter`)を通す。標準エラーへ書く前に書き出さないので、改行のない出力が誤りの行より後に出る(確かめた。`(display "a")(car 5)` で、端末に `Error: ...` が先に出た)。
- 生かせるもの: `read-line`、`peek-char`、`char-ready?` の骨組み。

### 4.10 誤りの位置

トークンと `Val` に位置の情報がない(`src/lexer.rs:7-38`)。誤りの報告は `Error: <種類>: <説明>` の1行で、ファイル、行、桁がない。リーダの誤りも位置なしである(`Parse error: Unterminated list`)。

### 4.11 資源の上限と深い再帰

- ホストの再帰が、評価器、リーダ(`parse_list` は cdr ごとに再帰する。`src/parser.rs:132`)、`equal?`(`src/builtins.rs:1251-1261`)、印字(car の方向)のすべてに残っている。20万要素のリストのリテラルを含むファイルは、読み取りでスタックあふれになった(確かめた)。
- Rust のスタックあふれは、捕まえられない異常終了(`fatal runtime error: stack overflow, aborting`、終了コード 134)である。基準の「Scheme の誤りとして終了コード 1」を満たさない。
- 上限として入っているもの: ソースの大きさ 1 MiB(`src/lexer.rs:41`)、`to_vec` のリストの長さ 100万(`src/types.rs:218`)、Web の要求の大きさ 100 KiB(`src/web.rs:12`)。ヒープと歩数の上限はない。

### 4.12 循環するデータ

`write`、`display`、`equal?` は循環を検出しない。プローブ `write-cyclic` は、メモリの上限 2 GiB に達して止められた。datum ラベルの印字、`write-shared`、`write-simple` はない。

### 4.13 表示に依存しない入口(セッションに当たるもの)

いちばん近いのは `eval_str(source: &str, env: &Rc<RefCell<Env>>) -> SchemeResult`(`src/eval.rs:18-25`)である。表示の層が3つ(ファイル、REPL、Web)とも、これと `make_global_env` を呼ぶ。ただし基準とは次の点が違う。

- 組み込みの手続きが `print!` で標準出力に直接書くので、出力を差し替えられない。Web の応答の `output` は常に空文字列である(`src/web.rs:51`、`src/web.rs:56`)。
- 誤りは文字列で、位置を持たない。
- 歩数で区切る評価、中断、入力待ちがない。
- 継続行の判定は、括弧を数える独自の関数である(`src/repl.rs:107-160`)。`#\(` や `|...|` の中の括弧で誤る。
- 束縛された名前の一覧を返す手段がない(`Env` の `bindings` は非公開)。

### 4.14 CLI の約束

| 約束 | いまの振る舞い(確かめた) | 差 |
| --- | --- | --- |
| 実行ファイルの名前 | `sucheme-rust` | 受け入れテストの `--cmd` にはこの名前を渡す。`sucheme` の名前にするかは計画で決める |
| `sucheme <file> [args...]` | 実行する。ただし先頭の `import` で止まる | `import` を受け付けない |
| 捕まえられない誤り | `Error: <種類>: <説明>` を標準エラーに書き、残りの式を捨てて終了コード 0 | 終了コードを 1 に、形を `error: <file>:<line>:<column>: <説明>` に。原因は `src/repl.rs:87-94` が誤りを表示して `Ok(())` を返すこと |
| 読み取りの誤り | 同上(1つの式も評価しない) | 同上 |
| `exit` | 引数の整数で終わる。`#f` は 0、`#t` は 0。整数でないと 0(`src/builtins.rs:2002-2009`) | `#f` は 1、整数以外は 1。`after` の呼び出し |
| `emergency-exit` | ない | 足す |
| ファイルを開けない | `Fatal error: No such file or directory (os error 2)`、終了コード 1(`src/main.rs:20-23`) | `cannot read <file>: <理由>`、終了コード 66 |
| 標準出力に書けない | Rust の `print!` が panic し、スタックトレースつきで終了コード 101 | `error: cannot write to standard output`、終了コード 74 |
| 引数なし | REPL。あいさつの2行を出し、プロンプトは `scheme> `(`src/repl.rs:12`、`src/repl.rs:31-33`) | プロンプトは `> `、あいさつなし |
| `--version` | `sucheme-rust 0.1.0`、終了コード 0 | 満たす |
| `--help`、`-h` | 使い方、終了コード 0 | 満たす |
| 知らないオプション | `Unknown option: <名前>` と使い方、終了コード 1(`src/main.rs:125-129`) | 終了コード 64 |
| `(command-line)` | 未束縛。引数は独自の `*argv*` に入る(ファイル名を含まない。`src/main.rs:146-159`) | `("prog.scm" "a" "b")` |
| `current-error-port` への書き込み | 標準出力に出る | 標準エラーへ、書く前に標準出力を書き出す |
| 標準ライブラリの読み込み | 実行ファイルの場所と作業ディレクトリから `scheme/stdlib.scm` を探す(`src/repl.rs:163-190`) | 実行ファイルだけで完結させる(後述) |

独自のオプション(`-e`、`-l`、`-i`、`-q`、`-n`、`--script`、`--web`、`--port`、`--bind`、`--jit`)がある。約束はこれらを禁じないが、知らないオプションの終了コード(64)と、ファイルより後の引数を Scheme に渡すこと(いまは `src/main.rs:120-124` で満たす)を保つ必要がある。

### 4.15 テスト

`cargo test` で 26 件の単体テストが通る(確かめた)。内訳は `src/eval.rs` 10、`src/lexer.rs` 6、`src/parser.rs` 5、`src/builtins.rs` 4、`src/repl.rs` 1。feature `llvm-backend` のときは `src/codegen.rs` の 10 件が加わる。`tests/` のディレクトリ(結合テスト)と、期待する出力つきの Scheme の振る舞いのテストはない。`examples/` の20本は文書の例で、出力を照合していない。規模のテスト、ファジング、ミューテーションの仕組みはない。

### 4.16 Web の実行環境(`web-runtime.md`)

| 項目 | いまの状態 | 根拠 |
| --- | --- | --- |
| 手段 | ブラウザの中で評価する形は無い。いまの Web UI は actix-web のサーバで評価する。この形は目標の基準を満たさない | `src/web.rs:3-4` |
| 構成 | クレートは1つで、評価器のモジュールと `repl`、`web` を同じバイナリに入れている。依存に actix-web、actix-files、rustyline と、任意の inkwell がある | `src/main.rs:3-9`、`Cargo.toml:19-24` |

手段は、言語のツールチェーンで WASM にする形になる(`wasm32-unknown-unknown` は Tier 2)。そのために、評価器を OS に触れないライブラリのクレートに分け、CLI(REPL、サーバ)と Web 版を、それぞれ別のクレートにする(評価器と CLI はワークスペースにまとめ、Web 版は下のとおりワークスペースの外に置く)。actix-web、rustyline、inkwell は、評価器と Web 版のクレートに入れない。Web 版のクレートだけが、WASM とのつなぎの依存を持つ。`web-runtime.md` の「2. 依存」に合わせ、Web 版のクレートは、ネイティブ版のワークスペースの外の Web 用のディレクトリに置き、自分の `Cargo.lock` を持たせる。評価器のクレートへはパスで依存する。ルートのワークスペースが Web 用のディレクトリを含まないように、ルートの `exclude` に入れるか、Web 版のクレートに空の `[workspace]` を書く(どちらにするかと、ネイティブ版のビルドが Web 版の依存を取得しないことを、計画で確かめる)。つなぎは、外部の依存(wasm-bindgen など)を使うか、`extern "C"` の公開と線形メモリの受け渡しを自分で書くかを、計画で選んで ADR に書く。評価器のクレートが WASM のターゲットでビルドできることを、全コミットの CI で確かめる。

### 4.17 利用者向けの文書(`manual.md`)

| 部 | いまの状態 |
| --- | --- |
| チュートリアル | `docs/TUTORIAL.md`(940 行)の1ページ。例に期待する出力が無く、検査されていない |
| ユーザーガイド | 無い。`README.md` と `docs/ONBOARDING.md` に使い方がある |
| リファレンス | 無い。準拠の状況は `docs/R5RS-COMPLIANCE.md` にある(R5RS か R7RS の項目の一覧で、ライブラリごとの索引ではない) |
| プログラム集 | `examples/` に 20 本の `.scm`。期待する出力のファイルは無く、CI で走らせていない |

使える部品: いまのチュートリアルとプログラムは、新しい文書の下書きになる。ただし、例の期待する出力は、目標の水準の処理系の出力で書き直し、検査のスクリプト(`doccheck/`)で確かめてから入れる。いまの文書の扱い(移す、残す、消す)は、フェイズ0の計画で決める。

## 5. 堅牢さと正しさの具体的な欠陥

確かめた入力と結果(`-n -e` で式を評価したもの)である。

| 入力 | 結果 | 正しい値 | 原因 |
| --- | --- | --- | --- |
| `(+ 9223372036854775807 1)` | `-9223372036854775808` | `9223372036854775808` | `src/builtins.rs:307` の `wrapping_add` |
| `(* 99999999999 99999999999)` | `1864711849423024129` | `9999999999800000000001` | `src/builtins.rs:369` の `wrapping_mul` |
| `(expt 2 100)` | `0` | `1267650600228229401496703205376` | `expt` の折り返し |
| `(expt 2 63)` | `-9223372036854775808` | `9223372036854775808` | 同上 |
| `(- 9007199254740993 1)` | `9007199254740991` | `9007199254740992` | `src/builtins.rs:347-358` が `f64` を経る |
| `(- 9223372036854775807 1)` | `9223372036854775807` | `9223372036854775806` | 同上 |
| `(abs -9223372036854775808)` | `-9223372036854775808` | `9223372036854775808` | `src/builtins.rs:461` の `i64::abs` |
| `(quotient -9223372036854775808 -1)` | panic、終了コード 101、スタックトレース | `9223372036854775808` | `src/builtins.rs:430` の `a / b` |
| `(make-vector -1)` | panic、終了コード 101 | 誤り(終了コード 1) | 負の長さを検査しない |
| `(exact 2.5)` | `2.5` | `5/2` | `src/builtins.rs:40-41` の取り違え |
| `(define (f . a) a)` | `improper list: (f . a)` | 定義できる | `src/eval.rs:228` |
| `(define p (delay (begin (display "x") 1))) (force p) (force p)` | `x` が2回出る | 1回だけ | promise をメモ化しない(`src/eval.rs:548-574`) |
| `(define p (make-parameter 10 (lambda (x) (* x 2)))) (p)` | `10` | `20` | 変換の手続きを無視する(`src/builtins.rs:2030-2056`) |
| `(parameterize ((p 2)) (p))`(`p` は 1 で作った) | `1` | `2` | `parameterize` が束縛をしない(`src/eval.rs:676-693`) |

整数の桁あふれの振る舞いは、ビルドの形で変わる。Cargo の公式の文書(Cargo 1.97.0 の `src/doc/src/reference/profiles.md`)によると、既定の `overflow-checks` は `dev` と `test` の profile で `true`、`release` で `false` である。Rust リファレンス(「Overflow」の節)は、overflow-checks が有効なら `+`、`-`、`*` の桁あふれで panic し、`/` と `%` の「最小の値を -1 で割る」は overflow-checks が無効でも panic すると定める。このリポジトリは `wrapping_*` を明示的に使う箇所(`+`、`*`)ではどちらの形でも黙って折り返し、`i64::abs` や単項の `-n`(`src/builtins.rs:338`)などの素の演算子の箇所では、`cargo test` では panic、`cargo build --release` では黙って折り返す。release ビルドで確かめた `(- -9223372036854775808)` は `-9223372036854775808` を返した。

そのほかの欠陥:

- 標準ライブラリが途中までしか読み込まれない。`scheme/stdlib.scm:66` の `(define (boolean=? . args) ...)` で、上の `define` の不具合により評価が止まる。`load_stdlib` は誤りを捨てる(`src/repl.rs:177`、`src/repl.rs:186` の `let _ = eval_str(...)`)ので、黙ってそれ以降(`iota`、`square`、`string-map`、`vector-map`、`let-values` など 66 行目以降の全部)が定義されない。`-n -e '(load "scheme/stdlib.scm")'` で `improper list: (boolean=? . args)` を確かめた。さらに、探す場所が実行ファイルから見た `../scheme/` と作業ディレクトリの `scheme/` なので、`target/release/` の実行ファイルを別のディレクトリで走らせると(受け入れテストはそうする)、まったく読まれない。
- 名前付き `let` によるメモリの漏れ(4.4)。
- `string-ref` と `string-set!` が長さに比例する(4.6)。
- Web のサーバ(`--web`)は、既定で `0.0.0.0` に開き(`src/web.rs:87`)、認証なしで任意の Scheme の式を評価する。コードを読んでの判断(実行はしていない): `(exit)` が `std::process::exit` を呼ぶのでサーバのプロセスが止まり、深い再帰はスタックあふれでプロセスごと異常終了し、`load` と `include` はサーバの権限で任意のパスを読む。歩数と時間の上限はない。静的ファイルの配信はディレクトリの一覧を出す(`src/web.rs:95-97`)。

## 6. 開発の基盤の状態

| 項目 | 状態 |
| --- | --- |
| 単体テスト | `cargo test`、26 件(feature つきで 36 件)。すべて通る |
| Scheme の振る舞いのテスト | ない |
| CI | `.github/workflows/ci.yml`: `main` と `copilot/**` への push、`main` への PR で、Ubuntu と Windows の `cargo fmt --check`、`cargo clippy`、`cargo build --verbose`、`cargo test --verbose`(`ci.yml:43-52`)。LLVM の feature のジョブ(`ci.yml:54-94`)。`main` でリリースのビルドと成果物の保存(`ci.yml:96-125`) |
| リリースの CI | `.github/workflows/release.yml`: `v*.*.*` のタグで Linux と Windows のバイナリを作り、GitHub Release を公開する |
| リント・フォーマット | `cargo clippy`(警告を誤りにしていない。rustc 1.97.0 の clippy で `src/eval.rs:873`、`src/eval.rs:966` に警告が2件)、`cargo fmt --check`(通る) |
| 型チェック | `cargo build` がこれを兼ねる |
| ロックファイル | `Cargo.lock` はコミット済み。ただし CI のコマンドに `--locked` がない |
| ツールチェーンの固定 | ない |
| 版、タグ、リリース | `0.1.0`。タグとリリースはない |
| Dependabot | 設定ファイルはない。ただし `dependabot[bot]` の PR(#8、#9)がマージされている。リポジトリの設定で、セキュリティの更新を有効にしていると推測する |
| 文書 | `README.md`、`docs/SOW.md`、`docs/ONBOARDING.md`、`docs/R5RS-COMPLIANCE.md`、`docs/TUTORIAL.md`、`docs/adr/ADR-001` から `ADR-005` |
| コミットの履歴 | 18 コミット。実装は 2026-02-21 の1日の PR(#1)で入り、以後は改名、Windows 対応、依存の更新だけ |

文書の記載と実態の食い違い(フェイズ0で直す対象):

- `README.md` と `docs/R5RS-COMPLIANCE.md` は「R5RS準拠」「付録マクロを含むR5RS仕様を完全実装」「`syntax-rules` 対応」「ハイジーンマクロ」と書くが、マクロの展開器はない。`call/cc` を「エスケープ継続」と書くが、脱出もしない。
- `docs/R5RS-COMPLIANCE.md` は `when`、`unless` を「stdlib.scm で実装」と書くが、評価器の特殊形式である。
- `Cargo.toml:6` の説明 `R5RS-compliant Scheme interpreter in Rust`。

## 7. 進め方への示唆

### (a) R7RS を直接の目標にするか、いまの水準を先に上げるか

R7RS を直接の目標にし、土台から積むこと(`phases.md` の前提)を推奨する。理由:

- いまの水準を上げる対象のほとんどが、評価器の形に依存している。継続、`dynamic-wind`、例外の条件オブジェクト、マクロの展開器、深い再帰、末尾呼び出しの残りの位置、歩数での区切りは、どれもホストの再帰で木を辿る `eval` の上には積めない。いまの形で R5RS の範囲を直しても、評価器を作り直すときに捨てることになる。
- 合格している 34 件のプローブは、基本の構文、リストと文字の手続き、整数の除算などで、新しい評価器でも同じ組み込みの手続きを移せば戻る。失うものが小さい。
- 例外として、フェイズ0で次の小さな修正を先に入れる価値がある(評価器の形に依存しない): `exact` と `inexact` の取り違えを直すこと、CLI の終了コード。ただし計画で「捨てる前提の修正」として扱うかを決める。

### (b) 評価器を作り直すか、いまの構造を生かすか

| 選択肢 | 内容 | pros | cons |
| --- | --- | --- | --- |
| A. 作り直す(推奨) | 前処理(展開とコアの形への変換)と、継続を明示的なデータにする機械を新しく書く。`Val` と組み込みの手続きは移して直す | 基準の性質(再入できる継続、100万段、歩数の区切り、位置)を最初から満たせる。`match` の網羅性で特殊形式の漏れを防げる | フェイズ1が大きい。ベンチマークは一時的に遅くなりうる(見込みを計画に書く) |
| B. いまの `eval` を残して、トランポリンと特殊形式を足す | `cond` などの末尾位置を直し、`call/cc` を Rust の `Result` による脱出で作る | 当面の合格の数を早く増やせる | 再入できる継続と100万段の再帰を満たせない(architecture.md 1章の「他の選択肢」)。最終的に作り直しが要り、二重の作業になる |
| C. 別スレッドに大きなスタックを与えて、いまの形の深さを稼ぐ | `std::thread::Builder::stack_size` で評価用のスレッドを作る | 深い再帰の一部のプローブがすぐ通る | 上限が動くだけで、あふれたときの異常終了は残る。継続の問題は解けない。基準の「ホストの言語のスタックの深さに左右されない」を満たさない |

いまの構造から生かせるもの:

- `Val` の直和型の骨組み(`src/types.rs:33-60`)。種類を足し、`Rc<RefCell<...>>` をどう扱うか(下の GC)を決めて移す。
- 組み込みの手続きのうち、状態を持たない純粋なもの(リスト、文字、文字列の比較、`c[ad]+r`、整数の除算の系統)。引数の検査と誤りの型を、閉じた失敗の種類に揃えて移す。
- `SchemeError` の `thiserror` による列挙は、「閉じた失敗の種類」の出発点になる。
- CI の骨組み(fmt、clippy、test、Windows の行列)。

捨てるもの: `eval.rs` の評価器の本体、`lexer.rs` と `parser.rs`(位置がなく、再帰で、数と文字の読み取りが基準に合わない)、`repl.rs` の継続行の判定、`load_stdlib` の探索の方法。

### (c) Rust で最適な実装にするために

生かすべき強み:

- 直和型と網羅的な `match`: 値の種類、中間表現の節点、継続のフレームの種類、失敗の種類を `enum` にすれば、種類を足したときの漏れをコンパイラが見つける(architecture.md 4章の要求にそのまま合う)。
- `Result` と `?`: 組み込みの手続きの失敗を値で返す形は、ホストの例外を投げっぱなしにしない設計(architecture.md 3章)に合う。panic を Scheme の誤りの経路に使わない規則を、clippy の `unwrap_used`、`arithmetic_side_effects` などのリントで機械的に守らせることを検討する(どのリントを使うかは計画で決め、clippy の文書で確かめる)。
- `char` は Unicode のスカラ値で、サロゲートを値として持てない(`core` の `primitive_docs.rs` の `char` の説明。`char::from_u32(0xD800)` が `None` を返すことを確かめた)。スカラ値の範囲の検査を型で保てる。
- `i64` の `checked_add`、`checked_mul`、`overflowing_*` で、桁あふれを検出して多倍長に昇格させる経路を書ける(`checked_add` が桁あふれで `None` を返すことを確かめた)。
- 歩数で区切る機械は、借用の規則と相性がよい(機械の状態を1つの構造体に閉じ、1歩を `&mut self` のメソッドにする)。

注意すべき特性:

- 多倍長整数と有理数は標準ライブラリにない。保守されている crate を選ぶ(候補の名前と保守の状況は、crates.io で実在と最新の公開日を確かめて ADR に書く)。自前で書くなら純粋な層として先に作る(architecture.md 9章)。
- 整数の桁あふれは、`release` では黙って折り返し、`dev` と `test` では panic する(5章)。テストとリリースで振る舞いが変わるので、素の演算子を使わず、`checked_*` と明示的な昇格にする。`i64::MIN / -1` と `i64::MIN % -1` はどちらの形でも panic する。
- メモリの管理: `Rc` は循環を回収しない。目標水準は循環するごみの回収を求める(goal.md 2章)。自前の回収器(ヒープを配列にし、値を添字で指して印付けと掃除をする形など)か、回収を伴う crate かを、フェイズ1の ADR で決める。`Rc<RefCell<...>>` を値の表現の中心に残すと、後から回収器に替えるのが大きな手戻りになる。
- スタック: Rust のスタックあふれは捕まえられない異常終了で、`catch_unwind` でも止められない。主スレッドのスタックの大きさは Rust が決めない(`std` の `thread/mod.rs` の「Stack size」の節)。受け入れテストは 8 MiB に固定する。ホストの再帰を残さないこと(architecture.md 5章)が、この言語では特に効く。
- 浮動小数点の印字: `f64` の `Display` は往復できる最短の桁を出すが、指数の形を使わない(`1e300` が 301 桁、確かめた)。`Debug` と `{:e}` は指数の形を使う。最短の桁だけを借りて、小数点と指数の書き方は自分で決める(architecture.md 9章)。数の読み取りに `str::parse::<f64>` をそのまま使わない(`inf` を数として受け付けることを確かめた)。
- 文字列: `String` は UTF-8 なので、添字での参照はバイトの位置を数え直す必要がある。`Vec<char>` で持つか、ASCII だけの文字列を区別して定数時間にするかを決める(architecture.md 10章)。Unicode の単純な大文字と小文字の写像と畳み込みは標準ライブラリにない。`char::to_uppercase` などは `SpecialCasing.txt` を含む完全な写像(最大3文字)を返す(`core` の `char/methods.rs`)。畳み込みの表は UCD から生成するか crate を使う。
- 標準出力: `std::io::Stdout` は `LineWriter` で、改行まで溜める(`std` の `io/stdio.rs`)。`print!` は書けないときに panic する(終了コード 74 の約束に合わない。5章)。出力はポートの抽象を通し、`write` の `Result` を見て誤りにする。`std::process::exit` は標準出力を書き出してから終わるが(`std` の `rt::cleanup` が `io::cleanup` を呼ぶ)、デストラクタは走らず、`BufWriter` は書き出されない(`std` の `process.rs` の `exit` の説明)。
- `panic = 'unwind'` が既定である。最後の防御として `main` で `catch_unwind` を使い、内部の不整合を「処理系の不具合」として終了コード 1 で報告することを検討する。

公式の文書の確かめ方について: doc.rust-lang.org はこのセッションのネットワークの設定で届かなかった。上の Rust と Cargo の仕様は、同じ文書の原稿である公式リポジトリ(`rust-lang/rust` のタグ `1.97.0`、`rust-lang/cargo` のタグ `rust-1.97.0`、`rust-lang/reference`)のソースで確かめた。

## 8. フェイズ0で整えるべきこと

- 受け入れテストを CI に入れる。実行ファイルは `target/release/sucheme-rust`(Windows では `.exe`)。いまは前置きつきで 0 件なので、基準値は `--no-prelude` で取り、その基準値からの後退で判定する。手順は `../common/process.md` の「5. 受け入れテストと CI」。
- 依存の取得をロックファイルどおりにする: CI の `cargo build`、`cargo test`、`cargo clippy` に `--locked` を付ける。
- ツールチェーンを固定する(`rust-toolchain.toml`)。CI の `dtolnay/rust-toolchain@stable` は、その日の stable を取るので、clippy の警告の有無が日によって変わる(rustc 1.97.0 で2件の警告を確かめた)。
- `cargo clippy` の警告を誤りにする(`-- -D warnings`)かを決める。
- GitHub Actions のアクションを SHA で固定し、`permissions` を最小にし、`persist-credentials: false` を付ける(現状と直す行は `ai-setup.md`)。
- `.github/dependabot.yml` を置き、`cargo` と `github-actions` に cooldown を付ける。
- ベンチマークの基準値を CI の環境で取り、記録する。
- 文書の誤った主張(6章の食い違い)を、事実の記載に直す。目標水準と現在地は `docs/roadmap.md` に書く。
- `actix-web` などの Web UI と LLVM の JIT を、引き上げの範囲でどう扱うか(残す、feature の後ろに隠す、外す)を決める。サーバの Web UI は、目標水準の「5. Web の実行環境」(ブラウザの中で評価する)を満たさない(4.16)。依存の大半が Web UI のためにあり、サプライチェーンの面と CI の時間に効く。外すなら ADR に書く。
- エージェント向けのファイル(`AGENTS.md`、`.claude/`、`.agents/skills/` など)は `ai-setup.md` を参照する。
