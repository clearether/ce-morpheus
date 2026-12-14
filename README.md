# ce-morpheus

蓋を閉じても Mac をスリープさせない設定（`pmset -a disablesleep 1`）を、メニューバーから ON/OFF するだけの小さなアプリ。配布用のビルドは無いので、自分でビルドして使う。

- アイコン: ON = 薬液入りのアンプル、OFF = 斜線入りの空のアンプル、不明 = アンプルと「?」（Morpheus がモルヒネの語源であることから）
- 表示はアプリ内のフラグではなく `pmset -g` の `SleepDisabled` を読む（起動時・メニューを開く直前・切り替え直後・60 秒ごと）。
- アプリの終了時に設定を元に戻さない。終了後も ON のままになる（再起動後に残るかは未確認。「注意」を参照）。

メニューの項目:

- 状態の表示（選べない）
- 「ON にする」／「OFF にする」
- 「許可設定を削除…」（自分の設定ファイルがあるときだけ）
- 「ログイン時に起動」（有効ならチェックが付く。承認待ちのときは「ログイン時に起動（承認待ち・選ぶと解除）」）
- 「終了」

## インストールと起動

```sh
./install.sh
```

`install.sh` は次の順に動く。更新するときも、同じく `./install.sh` を実行する。

1. `./build.sh` でビルドする。
2. 新版を `/Applications` の中に作った一時ディレクトリにコピーし、署名を確かめる（一時ディレクトリは終了時に消える）。
3. 自分のユーザーで動いている ce-morpheus を終了させる。
4. `/Applications/ce-morpheus.app` を新版で置き換えて、起動する。

次の場合は止まる。

- 署名を確かめられないとき。`/Applications` にインストール済みの旧版はそのまま。
- `/Applications/ce-morpheus.app` が別のアプリのとき（バンドル ID が `local.ce-morpheus` でない）。何も消さない。
- `/Applications` に書き込めないとき。特権は使わない。

`build/ce-morpheus.app` は作業用（`./build.sh` が毎回作り直す）。普段は `/Applications` のアプリを使う。

必要なもの: macOS 14 以上と、Swift 6 以上のツールチェーン（Xcode、または Command Line Tools）。Xcode 本体は必須ではない。Command Line Tools は `xcode-select --install` で入る。

- ビルドは `swift build`（SwiftPM）だけで、Xcode のプロジェクトは使わない。
- Command Line Tools だけでの確認は、Xcode も入っている端末で `DEVELOPER_DIR` を Command Line Tools に向けて `swift build -c release` が通るところまで（リンカが、存在しない検索パスの警告を 2 行出す）。Xcode の無い Mac で `./install.sh` を最後まで通す確認はしていない。
- どちらも無いと、ビルドで止まる。`/Applications` には何も入らず、インストール済みの旧版はそのまま。

### アイコンの再生成（必要なときだけ）

`Resources/` の PNG と `AppIcon.icns` は `Resources/src/generate.py` で作る。Python 3 と `rsvg-convert`（Homebrew の `librsvg`）が要る。`AppIcon.icns` は macOS 標準の `iconutil` で組み立てる。実行すると `Resources/` の画像を上書きする。

```sh
python3 Resources/src/generate.py
./install.sh
```

## 初回の設定（アプリ内で 1 回だけ）

`pmset -a disablesleep` は root が要る。アプリは切り替えのたびに `sudo -n`（パスワードを聞かない）で実行する。ターミナルでの作業は要らない。

1. パスワードなしの切り替えに失敗し、自分の設定ファイルがまだ無い場合、「初回の設定が必要です」という確認が出る（失敗の理由も添えられる）。「設定する」を押す。
2. 管理者の認証ダイアログが出るので、パスワードを 1 回入力する。認証は Touch ID ではなくパスワード入力になる見込み（macOS 27 では未確認）。
3. アプリが次のファイルを作り、切り替えを 1 回やり直す。やり直しが成功すれば、以降はダイアログなしで切り替わる。

- ファイル: `/private/etc/sudoers.d/ce-morpheus-<UID>`（`<UID>` は自分の数値ユーザー ID。`id -u` で分かる。`root:wheel`、`0440`。`visudo -cf` で構文を確かめてから置く）
- 中身（許可の主体は数値 UID で書く。名前だと `ALL` などと解釈され得るため）:

  ```
  #<UID> ALL=(root) NOPASSWD: /usr/bin/pmset -a disablesleep 0, /usr/bin/pmset -a disablesleep 1
  ```

設定ファイルは利用者ごとに分かれる。アプリが作る・消す・表示するのは、自分の UID のファイルだけ。

自分の設定ファイルがすでにあるのに切り替えに失敗した場合は、設定のやり直しは勧めず、失敗の理由をアラートで示す。

注意: 同じユーザーで動くプロセスなら、どのアプリでもこの 2 コマンドを呼べる。それ以外のコマンドや `pmset` のほかの設定は許可しない。

### 許可設定の削除

メニューの「許可設定を削除…」から消せる（自分の設定ファイルがあるときだけ表示される）。管理者のパスワードを 1 回入力する。削除しても今の ON/OFF は変わらない。ON のまま削除すると、OFF に戻すときにもう一度設定が要る。

アプリが動かないときは、ターミナルで消せる: `sudo rm /private/etc/sudoers.d/ce-morpheus-$(id -u)`

## ログイン時の起動

メニューの「ログイン時に起動」を選ぶと、ログイン項目に登録される（ServiceManagement の `SMAppService.mainApp`）。チェックが付いていれば有効。もう一度選ぶと解除する。既定は無効で、アプリが勝手に登録することはない。

- 登録は、アプリのバンドル ID と場所に結び付く。必ず `/Applications/ce-morpheus.app` から起動したアプリのメニューで登録する。この端末での実験では、作り直して署名が変わっても、同じ場所なら登録は有効のままだった。
- 以前に `build/ce-morpheus.app` から登録していた場合、この端末では、`/Applications` から起動したあと、登録の記録の場所が自動で `/Applications/ce-morpheus.app` に変わった（`sfltool dumpbtm` の URL で確認）。違う場所のままなら、`/Applications` のアプリのメニューで一度解除して、登録し直す。同じバンドル ID なので、`build/ce-morpheus.app` を直接起動しないこと（記録の場所が戻る可能性がある。未確認）。
- 項目名が「ログイン時に起動（承認待ち・選ぶと解除）」のときは、登録はされているが、まだ許可されていない。システム設定の「ログイン項目」で ce-morpheus を許可すると有効になる。登録をやめるときは、その項目を選ぶ。
- 実際にログイン時に起動するかは、まだ確かめていない。
- この端末では、解除したあとも、システムのバックグラウンド項目の記録に「無効」の項目が残った（`sfltool dumpbtm` で見える）。

## 手作業での ON/OFF と状態確認（アプリが動かないとき）

```sh
sudo pmset -a disablesleep 1     # ON
sudo pmset -a disablesleep 0     # OFF
pmset -g | grep SleepDisabled    # 1 = ON、0 または行なし = OFF
```

## 注意

- ON のまま蓋を閉じた本体を、カバンや寝具の上など熱がこもる場所に置かない。
- ON はアプリを終了しても残る（再ログイン後も残るという報告あり。再起動後に残るかは未確認）。使い終わったら OFF に戻す。

## アンインストール

1. ON なら、アプリのメニューで「OFF にする」を選んで戻す。
2. メニューの「許可設定を削除…」で設定ファイルを消す。
3. 「ログイン時に起動」にチェックが付いているか、「承認待ち」と出ていれば、選んで解除する。
4. メニューの「終了」でアプリを閉じる。
5. `/Applications/ce-morpheus.app` を削除する。
6. このフォルダ（`build/` と `.build/` を含む）を削除する。

アプリが動かない場合、1 と 2 は「手作業での ON/OFF」のコマンドと `sudo rm /private/etc/sudoers.d/ce-morpheus-$(id -u)` で代わりにできる。3 は、システム設定の「ログイン項目」から外す。

### 旧版の手順で設定していた場合

以前の README は、ターミナルで `/etc/sudoers.d/ce-morpheus`（UID の付かない名前）を作る手順だった。このファイルが残っていると、その許可で切り替えが成功するため、アプリは新しい設定ファイルを作らない。UID 付きの設定ファイルが無ければ、メニューの「許可設定を削除…」も出ない。アンインストール後も許可が残る。

`ls /etc/sudoers.d/` で `ce-morpheus` という名前のファイルがあれば、中身が自分用の規則であることを確かめてから `sudo rm /etc/sudoers.d/ce-morpheus` で消す。消したあと、UID 付きの設定ファイルが無く、次の切り替えが権限不足で失敗すれば、新しい方式の設定が始まる。

## ライセンス

MIT License。全文は [LICENSE](LICENSE) を参照。アイコン（`Resources/` の画像と `Resources/src/app.svg`）も同じライセンスで扱う。
