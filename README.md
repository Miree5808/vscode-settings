# vscode-settings

VS Code のユーザー設定と拡張機能を管理するリポジトリです。
Windows と Ubuntu で共有し、どちらの PC からも変更します。

| ファイル | 内容 |
|---|---|
| `settings.json` | ユーザー設定 |
| `extensions.txt` | インストールする拡張機能の一覧 |

コマンドはすべて **Git Bash** もしくは **Bash** で実行します。

コマンド中の `$USER_DIR` は VS Code のユーザー設定のフォルダです。次の行で Windows と Ubuntu のどちらでも正しい場所が入ります。

```bash
USER_DIR="${APPDATA:-$HOME/.config}/Code/User"
```

## 準備する

### 1. clone する

```bash
mkdir -p ~/hub && cd ~/hub
git clone https://github.com/Miree5808/vscode-settings.git
cd vscode-settings
```

push するには、このリポジトリに書き込める GitHub アカウントでの認証が必要です。コミットに使う名前とメールアドレスも設定しておきます。

### 2. 設定と拡張機能を反映する

今の `settings.json` は `settings.json.bak` に控えてから上書きします。

```bash
USER_DIR="${APPDATA:-$HOME/.config}/Code/User"
mkdir -p "$USER_DIR"
[ -e "$USER_DIR/settings.json" ] && cp "$USER_DIR/settings.json" "$USER_DIR/settings.json.bak"
cp settings.json "$USER_DIR/settings.json"
for e in $(tr -d '\r' < extensions.txt); do code --install-extension "$e"; done
```

### 3. 確認する

- VS Code を再起動する
- 表示が日本語にならない場合は、コマンドパレットの `Configure Display Language` で日本語を選ぶ

## 同期する

### 1. 手元の内容をリポジトリにコピーして確認する

```bash
cd ~/hub/vscode-settings
USER_DIR="${APPDATA:-$HOME/.config}/Code/User"
cp "$USER_DIR/settings.json" settings.json
code --list-extensions > extensions.txt
git diff
```

`git diff` に、この PC で自分が変えた内容だけが出ていることと秘密情報がないことを確認します。何も出なければ手元の変更はありません。

### 2. コミット、取り込み、反映、push

```bash
git add settings.json extensions.txt
git diff --cached --quiet || git commit -m "Update VS Code settings"
git pull --rebase &&
cp settings.json "$USER_DIR/settings.json" &&
for e in $(tr -d '\r' < extensions.txt); do code --install-extension "$e"; done &&
git push
```

### 競合した場合

両方の PC で同じ箇所を変えると `git pull --rebase` で止まります。この場合、手元の設定はまだ変わっていません。

1. 競合したファイルを開き、残す内容に直して `<<<<<<<` などの行を消す
2. `git add <ファイル名>` を実行してから `git rebase --continue`
3. 次を実行する

```bash
cp settings.json "$USER_DIR/settings.json" &&
for e in $(tr -d '\r' < extensions.txt); do code --install-extension "$e"; done &&
git push
```

## 注意

- `git pull` だけを単独で実行しないでください。手元に反映しないまま次の同期をすると、もう1台の変更を古い内容で上書きします。必ず上の「同期する」の手順を使います。
- 拡張機能をアンインストールしても、もう1台からは自動で削除されません。同期した後に手動で削除してください。削除しないまま次の同期をすると、`extensions.txt` に戻ります。
- `terminal.integrated.*.windows` など Windows 用の設定は、Ubuntu では無視されます。
- VS Code の Settings Sync は併用しないでください。
- API キーやトークンなどの秘密情報はコミットしないでください。
