# 社会 暗記トレーニング

中学受験の地理・歴史を、地図と4択・赤シートカードで覚えるWebアプリです。

## GitHub Pages での公開手順
1. GitHubで新しいリポジトリを作る（例：`shakai-anki`）
2. このフォルダの中身（index.html / data.json / maps / .nojekyll / README.md）をリポジトリの直下にアップロード
3. リポジトリの Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save
4. 数分後に `https://<ユーザー名>.github.io/shakai-anki/` で開けます

## 注意
- `data.json` を fetch で読み込むため、index.html をダブルクリックで直接開くと動きません（GitHub Pages や `python3 -m http.server` などのサーバー経由で開いてください）。
- 成績は各端末のブラウザ（localStorage）に保存されます。
- 問題の元：ちびむすドリルの地理テスト・祭りプリント、「まるっとチェック 社会」巻末の歴史人物・歴史年代。リポジトリを公開（Public）にすると誰でも見られるので、教材の扱いが気になる場合は Private リポジトリ＋有料プランの Pages か、限定公開の方法を検討してください。
