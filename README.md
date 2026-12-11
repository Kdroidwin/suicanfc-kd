# suicanfc kd

このAndroidアプリは、日本で広く利用されている交通系NFCカード **Suica** 、**Pasmo** 、**ICOCA** 、**manaca**などのデータを読み取り、表示するために作られています。

このアプリでは、カードから取得した **データを確認** することができます。
プライバシー重視でインターネットに接続する権限はないためテレメトリなどはありません。

## APKのダウンロード

### エンドユーザー向け

1. [GitHub Releases](https://github.com/Kdroidwin/suicanfc-kd/releases)を開きます。
2. 最新のリリースから`SuicaNFC-KD-vX.Y.Z.apk`をダウンロードし、Android端末でインストールします。
3. 同じリリースに`.apk.sha256`がある場合は、APKと一緒にダウンロードしてSHA-256を照合してください。

Androidでは、APKを開いたときに表示される案内に従って、この提供元からのアプリのインストールを許可してください。Google Play以外から入手したAPKのインストールに不慣れな場合は、端末の設定画面から許可してください。

署名付きAPKは、メンテナーがバージョンタグを公開したときにGitHub ActionsがビルドしてReleaseへ添付します。通常の利用では、上記GitHub ReleasesからAPKを取得してください。

### リポジトリ管理者向け：署名付きビルドの設定

Actionsで既存のリリース鍵を使うには、リポジトリの **Settings → Secrets and variables → Actions** に次のRepository secretsを登録してください。JKSと`app/keystore.properties`はGitへ追加しないでください。

| Secret名 | 値 |
| --- | --- |
| `RELEASE_KEYSTORE_BASE64` | リリース用JKSファイル全体をBase64にした値 |
| `RELEASE_STORE_PASSWORD` | キーストアのパスワード |
| `RELEASE_KEY_ALIAS` | 署名鍵のalias |
| `RELEASE_KEY_PASSWORD` | 署名鍵のパスワード |

Linuxでは`base64 -w 0 suicanfc-kd-externaldb-release.jks`、macOSでは`base64 < suicanfc-kd-externaldb-release.jks | tr -d '\n'`でJKSのBase64値を作れます。その値やパスワードをチャット、Issue、ソースコードに貼らず、Actions secretに直接登録してください。Workflowは署名済みAPKの証明書SHA-256が既存リリース鍵と一致することも確認します。

ワークフローが既定ブランチに反映された後、書き込み権限を持つメンテナーは[Actions](https://github.com/Kdroidwin/suicanfc-kd/actions/workflows/build-signed-release.yml) → **Build signed release APK** → **Run workflow** から手動ビルドできます。手動ビルドはReleaseを公開せず、成功後に表示される`SuicaNFC-KD-signed-APK` Artifactを作成します。公式Releaseを公開する場合は、アプリの`versionName`と一致する`vX.Y.Z`タグをpushしてください。例えば`versionName`が`1.8.7`ならタグは`v1.8.7`です。タグと版数が違うとビルドを停止します。

ArtifactはGitHub Actionsの実行結果ページから取得できます。GitHubへのサインインとリポジトリ読み取り権限が必要です。Actions Artifactは90日で期限切れになります。長期配布する場合は、バージョンタグから作成されたGitHub Releaseを利用してください。

APKのハッシュをLinux/macOSで確認する例：

```sh
sha256sum -c SuicaNFC-KD-vX.Y.Z.apk.sha256
```

Windows PowerShellの場合：

```powershell
Get-FileHash .\SuicaNFC-KD-vX.Y.Z.apk -Algorithm SHA256
```

## 対応
おそらく日本1の対応数です。

- 駅 約9500
- 改札 約4万6千
- バス停 約5万
- 店 約3万



## 機能

- SuicaおよびPasmoカードなどのデータを読み取り、表示します。
- データを確認しやすいインターフェースを提供します。
- カードデータは安全かつプライベートに扱われます。
- テーマ変更
- 背景、タブアイコン変更
- フローティング下部ナビゲーションと半透明フロスト調表示
- アプリ名の位置調整
- 表示カスタマイズ
- 履歴保存
- 複数のカードに対応
- Suica/ICOCA判定
- カード名手動編集
- タイトル名手動編集
- 駅、鉄道会社名手動編集（手動編集した部分は更新しないように）
- CSV JSON Notion 形式でインポート　エクスポート
- 統計機能
- テーマ変更・アクセント色の変更
- メモ機能
- タグ機能
- 履歴検索　フィルタ
- ウィジェット対応

## Credits
- [SuicaNFCReader](https://github.com/edenparadisus/SuicaNFCReader)
- [Metrodroid](https://github.com/metrodroid/metrodroid)
- Codex
