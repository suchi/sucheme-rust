# エージェント向けのファイルの整え方(Rust の実装)

フェイズ0の最初のセッションで、エージェント向けのファイルを、キットの雛形(`docs/upgrade/common/ai/`)に合わせて整えるときの、このリポジトリに固有の情報である。手順と規則は `docs/upgrade/common/ai/README.md` が正であり、ここでは繰り返さない。

調べた版: コミット `abf9caf7b558c975f1e7fe95224c10c7761079db`(2026-11-23、`main`)。ファイルの行番号はこのコミットのもの。

## 1. いまのエージェント向けのファイル

エージェント向けのファイルは1つもない。

| ファイル | 状態 |
| --- | --- |
| `AGENTS.md` | ない |
| `CLAUDE.md` | ない |
| `.github/copilot-instructions.md` | ない |
| `.claude/`(設定、フック、スキル) | ない |
| `.agents/skills/` | ない |
| `.github/dependabot.yml` | ない |

エージェントの判断に関わる既存の文書と設定は次のとおりである。雛形のファイルを置くときに、中身を照らし合わせる。

| ファイル | 行数 | 言語 | 中身 |
| --- | --- | --- | --- |
| `README.md` | 186 | 日本語 | 特徴、ビルドと実行の例、CLI のオプション、LLVM JIT、構成、文書の一覧 |
| `docs/ONBOARDING.md` | 387 | 日本語 | 事前準備、ビルド、構成、開発の流れ(`cargo test`、`cargo clippy`、`cargo fmt`)、組み込みの手続きと特殊形式の足し方、CI |
| `docs/SOW.md` | 136 | 日本語 | 作業の範囲(R5RS への準拠、Web UI、CI/CD) |
| `docs/adr/ADR-001` から `ADR-005` | 52〜91 | 日本語 | 言語の選択、トランポリンによる末尾呼び出し、標準ライブラリを Scheme で書くこと、actix-web、LLVM JIT |
| `.editorconfig` | 29 | - | UTF-8、LF、`*.rs` は4桁の空白、YAML は2桁 |
| `.cargo/config.toml` | 9 | - | `LLVM_SYS_170_PREFIX` の既定値(`force = false`) |
| `.gitignore` | 38 | - | `target/`、`.scheme_history`、`**/mutants.out*/`(cargo-mutants の出力)など |

これまでの実装は、GitHub Copilot のコーディングエージェント(`copilot-swe-agent[bot]`)が PR #1、#5、#7 で書いた。CI が `copilot/**` のブランチへの push でも走るのは、そのためである(`.github/workflows/ci.yml:5`)。

## 2. 古い点、雛形や実態と食い違う点

| 箇所 | 食い違い | 根拠 |
| --- | --- | --- |
| `README.md:3`、`:9`、`Cargo.toml:6`、`docs/SOW.md:13` | 「R5RS準拠」「付録マクロを含むR5RS仕様を完全実装」と書くが、`syntax-rules` の展開器がなく、受け入れテストのマクロのプローブは 0/12 | `src/eval.rs:279-287`、`current-state.md` 4.7 |
| `docs/R5RS-COMPLIANCE.md:30`、`:248`、`:275`、`:278` | `define-syntax`、`syntax-rules`、ハイジーンマクロを実装済み、`call/cc` をエスケープ継続と書く。`call/cc` は脱出もしない | `src/eval.rs:609-620`、`src/eval.rs:770-773` |
| `docs/R5RS-COMPLIANCE.md:349` | `(display (call/cc (lambda (k) (k 42) 100)))` の結果を `42` と書くが、実際は `100` | 走らせて確かめた |
| `docs/ONBOARDING.md` の「stdlib.scm の拡張」 | 「起動時に自動的にロードされます」と書くが、`scheme/stdlib.scm:66` で評価が止まり、誤りは捨てられる。作業ディレクトリによっては探しても見つからない | `src/repl.rs:163-190` |
| `docs/ONBOARDING.md` の事前準備 | Rust「1.70以上」と書くが、根拠がない(`Cargo.toml` に `rust-version` がない)。この文書の確認は rustc 1.97.0 だけで行った。1.70 で `Cargo.lock`(version 4)を扱えるかは確かめていない | `Cargo.toml`、`Cargo.lock:3` |
| `docs/ONBOARDING.md` のプロジェクト構成 | `src/codegen.rs`、`.cargo/` が載っていない | ファイルの一覧 |
| `docs/ONBOARDING.md`、`README.md` の検証の手順 | `cargo build`、`cargo test`、`cargo clippy` に `--locked` がない。雛形はロックファイルどおりに入れることを求める | 雛形の `AGENTS.md` の「セキュリティ」 |
| `.github/workflows/ci.yml:46` | `cargo clippy` の警告を誤りにしていない。rustc 1.97.0 では `--all-targets -- -D warnings` で3件の誤りになる | 走らせて確かめた |

雛形の `AGENTS.md` に移すとよい、リポジトリ固有の知識:

- Windows でもビルドとテストを通す(CI の行列 `ci.yml:20`、`README.md` の Windows の節)。移す先: 「検証コマンド」の表の注記か、`docs/handoff.md`。
- feature `llvm-backend` は、システムの LLVM 17 と `LLVM_SYS_170_PREFIX` が要り、既定のビルドには入らない(`.cargo/config.toml`、`Cargo.toml:13-17`)。移す先: 「検証コマンド」の表の注記。引き上げの範囲で残すかは計画で決める。
- `.editorconfig` の書式の規則。移す先: 移さず、`cargo fmt` に任せる旨だけを「検証コマンド」に書く。
- `docs/ONBOARDING.md` の「組み込み手続きの追加方法」と「特殊形式の追加方法」は、評価器を作り直すと成り立たなくなる。移さない。

## 3. 雛形の `AGENTS.md` の `<...>` を埋める案

`<言語>` は Rust。検証コマンドの表の案である。「確かめた」は、作業用の複製で rustc 1.97.0、cargo 1.97.0 で走らせたことを指す。

| 用途 | コマンド | 層 | 確かめたか |
| --- | --- | --- | --- |
| セットアップ | `cargo fetch --locked` | - | 確かめた(終了コード 0) |
| 単体テスト | `cargo test --locked` | L1 | 確かめた(26 件が通る) |
| Scheme の振る舞いのテスト | まだない。期待する出力つきの `.scm` を `tests/` の結合テストから走らせる形を、フェイズ0か1の計画で決める | L1 | - |
| 受け入れテスト | `cargo build --release --locked` のあとで `python3 docs/upgrade/common/acceptance/run_acceptance.py --cmd "$PWD/target/release/sucheme-rust" --json acceptance.json all` | L1 | `--no-prelude` の形で確かめた。前置きつきの形はいまは全件が落ちる。表に書くコマンドの形(`--no-prelude`、`--baseline`)は雛形の行に従い、ここの案からは `--cmd` の値だけを使う |
| 受け入れテストの実行スクリプトのテスト | `python3 -m unittest discover -s docs/upgrade/common/acceptance` | L1 | このリポジトリにはまだ置いていない |
| 文書の検査のスクリプトのテスト | `python3 -m unittest discover -s docs/upgrade/common/doccheck` | L1 | このリポジトリにはまだ置いていない |
| 文書の検査、Web 版のビルドとテスト | フェイズ1で足す(雛形の表の行) | L1 | - |
| 規模を試すテスト | まだない | L2 | - |
| ベンチマーク | `python3 docs/upgrade/common/acceptance/run_acceptance.py --cmd "$PWD/target/release/sucheme-rust" --json bench.json bench` | L3 | `--no-prelude` の形で確かめた(7本とも正しい出力) |
| リント・フォーマット | `cargo fmt --check` と `cargo clippy --locked --all-targets -- -D warnings` | L1 | `cargo fmt --check` は通る。clippy は3件の誤り(`src/eval.rs:873`、`src/eval.rs:966` の `useless_conversion`、テストの中の `approx_constant`)。フェイズ0で直してから表に入れる |
| 型チェック | `cargo check --locked`(`cargo build` が兼ねるので、表では「ビルドが兼ねる」と書いてもよい) | L1 | 確かめた |
| ビルド | `cargo build --release --locked` | L1 | 確かめた。取得のあとは `--offline` でも通る |

注記として書くこと:

- 受け入れテストの実行スクリプトは、プログラムごとに新しい一時ディレクトリを作業ディレクトリにして走らせる。`--cmd` の中の相対パスは、実行スクリプトが絶対パスに直す(`acceptance/README.md`)ので、リポジトリのルートから `--cmd ./target/release/sucheme-rust` と渡してよい。CI では、作業ディレクトリに頼らないよう絶対パスで渡すのが確実である。
- 実行ファイルの名前は `sucheme-rust` である(`Cargo.toml:9-11`)。CLI の約束の `sucheme` に合わせて改名するかは計画で決め、変えたら表を同じ PR で直す。
- ロックファイルどおりに入れる: `--locked` は、`Cargo.lock` がないときと、解決の結果がロックファイルを変えようとするときに誤りで止める(Cargo 1.97.0 の文書 `src/doc/man/includes/options-locked.md`)。`--frozen` は `--locked` と `--offline` の両方である。CI は `cargo fetch --locked` のあと、ビルドとテストを `--frozen` で走らせる形にできる。
- インストールスクリプトに当たるもの: Cargo は、依存の `build.rs`(ビルドスクリプト)を、その依存をビルドする直前にコンパイルして実行する(Cargo の文書 `src/doc/src/reference/build-scripts.md`)。手続きのマクロもコンパイルの時に実行される。依存のビルドスクリプトを一律に止める設定は、Cargo の文書に見当たらない(`links` を持つ依存についてだけ、設定で上書きして実行を省ける)。いまの `Cargo.lock` には、ビルドスクリプトを持つ依存(`anyhow`、`serde`、`serde_json`、`libc`、`proc-macro2`、`httparse`、`zstd-sys` など)が入っている。ほとんどが Web UI(`actix-web`)の推移的な依存なので、Web UI を外すか feature の後ろに置くと、実行されるビルドスクリプトが減る。雛形の「要らなければ実行しない」は、この言語では「依存を減らし、`--locked` で版を固定する」で代える、と `AGENTS.md` に書く。

## 4. `.claude/settings.json` の `allow` に足す行

雛形の `allow` に、次を足す。

```json
"Bash(cargo fetch --locked:*)",
"Bash(cargo build:*)",
"Bash(cargo check:*)",
"Bash(cargo test:*)",
"Bash(cargo clippy:*)",
"Bash(cargo fmt --check:*)",
"Bash(cargo fmt:*)",
"Bash(cargo tree:*)",
"Bash(cargo metadata:*)",
"Bash(cargo --version)",
"Bash(rustc --version)",
"Bash(./target/release/sucheme-rust:*)",
"Bash(./target/debug/sucheme-rust:*)"
```

雛形の `ask` に、次を足す。依存とロックファイルを変える操作と、ツールを入れる操作である。

```json
"Bash(cargo add:*)",
"Bash(cargo remove:*)",
"Bash(cargo update:*)",
"Bash(cargo install:*)",
"Bash(cargo generate-lockfile:*)",
"Bash(cargo publish:*)",
"Bash(rustup:*)"
```

- `cargo run -- --web` は、既定で `0.0.0.0` に開いて任意の式を評価するサーバを立てる(`src/web.rs:87`)。`cargo run:*` は `allow` に入れない。
- `cargo clippy --fix` と `cargo fmt`(書き換える形)は作業ツリーを変える。雛形の方針(フィーチャーブランチの日常の操作は許可)に合うので `allow` に置くが、未コミットの変更があるときに使わせない規則を `AGENTS.md` に書く。

## 5. `.github/dependabot.yml`

使っているエコシステムは2つである。

| エコシステム | `package-ecosystem` | `directory` | 対象 |
| --- | --- | --- | --- |
| Cargo | `cargo` | `/` | `Cargo.toml`、`Cargo.lock` |
| GitHub Actions | `github-actions` | `/` | `.github/workflows/ci.yml`、`release.yml` |

雛形の `dependabot.yml` の `<package-ecosystem>` を `cargo` にし、`github-actions` の項はそのまま残す。どちらにも `cooldown: default-days: 7` を付ける。GitHub の文書(`github/docs` の `dependabot-options-reference.md`)によると、`cooldown` は Cargo と GitHub Actions の両方で `default-days` を使え、Cargo は `semver-major-days` などの版の段ごとの日数も使える。

注意:

- `cooldown` が効くのはバージョンの更新だけで、セキュリティの更新には効かない(同じ文書)。このリポジトリでは、設定ファイルがないのに `dependabot[bot]` の PR(#8、#9)がマージされている。リポジトリの設定でセキュリティの更新が有効になっていると推測する(設定の画面は確かめていない)。セキュリティの更新の PR は待ち期間なしに来るので、レビューで公開日を確かめる規則を `AGENTS.md` に書くとよい。
- Cargo 自身の待ち期間の設定: Cargo 1.97.0 の文書(`src/doc/src/reference/config.md`)に、公開からの日数で依存を選ぶ安定の設定はない。不安定の機能として、`cargo generate-lockfile -Zunstable-options --publish-time <time>` が、指定した時刻より新しいパッケージを解決の対象から外す(`src/doc/src/reference/unstable.md` の「lockfile-publish-time」、追跡の Issue は rust-lang/cargo#16271)。nightly のツールチェーンが要るので、この実装では使わず、Dependabot の `cooldown` と `--locked` で守る、と `AGENTS.md` に書く。
- `inkwell`(feature `llvm-backend`)の依存も `Cargo.lock` に入っているので、Dependabot の対象になる。

## 6. CI の現状と直す点

雛形のセキュリティの規則(アクションを SHA で固定する、`permissions` を最小にする、`actions/checkout` に `persist-credentials: false`)に照らすと、すべて満たしていない。

| ファイルと行 | 現状 | 直す点 |
| --- | --- | --- |
| `ci.yml:24`、`:59`、`:103`、`release.yml:28`、`:82` | `actions/checkout@v4` | SHA で固定し、`persist-credentials: false` を付ける |
| `ci.yml:27`、`:62`、`:106`、`release.yml:31` | `dtolnay/rust-toolchain@stable`(ブランチの参照) | SHA で固定する。ツールチェーンの版は `rust-toolchain.toml` か `toolchain:` の入力で固定する |
| `ci.yml:33`、`:72`、`:109`、`release.yml:36` | `actions/cache@v4` | SHA で固定する |
| `ci.yml:121`、`release.yml:69` | `actions/upload-artifact@v4` | SHA で固定する |
| `release.yml:85` | `actions/download-artifact@v4` | SHA で固定する |
| `release.yml:90` | `softprops/action-gh-release@v2` | SHA で固定する |
| `ci.yml` 全体 | `permissions` がない(リポジトリの既定の権限になる) | 最上位に `permissions: contents: read` を置く |
| `release.yml:12` の `build` | `permissions` がない | `contents: read` |
| `release.yml:78-79` の `release` | `contents: write` | 公開のジョブだけに残す |
| `ci.yml:46`、`:49`、`:52`、`:82`、`:87`、`:92`、`:118`、`release.yml:45` | `cargo` に `--locked` がない | `--locked` を付ける |
| `ci.yml:68-69` | `apt-get install -y llvm-17-dev libpolly-17-dev`(版の固定なし) | LLVM のジョブを残すなら、扱いを計画で決める |
| `release.yml:4-6`、`:90-95` | `v*.*.*` のタグを push すると、すぐに GitHub Release を公開する(`draft: false`) | `phases.md` の「リリースを公開する操作は、人間が承認してから行う」に合わせ、`draft: true` にするか、承認の要る environment を使う |

受け入れテストを CI に足すときの注意:

- Ubuntu のジョブにだけ足す。実行スクリプトのスタックとメモリの上限は Linux の機能を使う(`../common/acceptance/README.md` の「仕組み」)。Windows の行列には足さない。
- 成果物の場所は `target/release/sucheme-rust`。`cargo build --release --locked` のあとで、`--cmd "$GITHUB_WORKSPACE/target/release/sucheme-rust"` と絶対パスで渡す。
- いまの `test` ジョブは debug のビルド(`cargo build --verbose`)である。debug のビルドは整数の桁あふれで panic し、release のビルドは折り返す(`current-state.md` 5章)。受け入れテストとベンチマークは、利用者が使う release のビルドで走らせる。
- 結果の JSON を `actions/upload-artifact` で残す。いまは前置きつきで全件が落ちるので、基準値は `--no-prelude` で取り、CI はその基準値からの後退で判定する。手順と基準値のファイルは `../common/process.md` の「5. 受け入れテストと CI」 に従う。
- `actions/cache` の鍵は `Cargo.lock` のハッシュである(`ci.yml:39`)。`target` を含めてキャッシュしているので、受け入れテストの前に必ずビルドの段を走らせる。

## 7. フックとスキル

フック(`docs/upgrade/common/ai/hooks/`):

- `block-dangerous-git.sh` と `protect-config.sh` は、そのまま使える。言語に依存する部分はない。
- `block-copilot-review.sh` も、言語に依存しないので、そのまま使う。GitHub の Copilot へのコードレビューの依頼を止める(`../common/process.md` の「外部のレビュー」)。`settings.json` の雛形どおりに登録する。
- 3つとも `/bin/sh` と `jq` を前提にする。`README.md` は Windows での開発も案内しているので、Windows でエージェントを使うなら Git Bash か WSL と `jq` が要る、と `AGENTS.md` の前提のツールに書く。
- `protect-config.sh` が守る対象に、`rust-toolchain.toml` と `.cargo/config.toml` を足すことを検討する。どちらもビルドの環境(ツールチェーンの版、環境変数)を変える。足すなら `case` の行に `*rust-toolchain.toml* | *.cargo/config.toml*` を加える。
- 置いたら実行権限を付け、危険な操作を1つ試して止まることを確かめる(`../common/ai/README.md` の3章。`block-copilot-review.sh` は本物の PR で試さず、同じ節のとおり JSON を直接流して確かめる)。

スキル(`docs/upgrade/common/ai/skills/`):

| スキル | この言語で埋める、変えること |
| --- | --- |
| `acceptance` | `<実行ファイル>` は `$PWD/target/release/sucheme-rust`(絶対パス)。走らせる前に `cargo build --release --locked` を走らせる手順を足す |
| `slice` | ミューテーションの手順は、手で書き換える形のままでよい。ツールを使うなら cargo-mutants が候補(`.gitignore` に出力の除外がすでにある)だが、導入は依存の追加と同じく人間の承認と ADR が要る。`cargo test --locked` と clippy を L1 として走らせる |
| `release` | `Cargo.toml` の `version` を上げる手順を足す。タグの push で `release.yml` が公開まで進むので、上の CI の修正が済むまでは、タグを打つ前に人間の承認を取る手順を明示する |
| `adversarial-review` | 検出器の一覧に、Rust に固有の点を足す: 素の算術演算子による桁あふれ(release で黙る)、`unwrap` と `expect` と添字による panic、`Rc` の循環、ホストの再帰の残り、`print!` の失敗による panic |
| `session-handoff`、`adr`、`grill-me` | 変える点はない |
