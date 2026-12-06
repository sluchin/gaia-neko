# 環境構築

gaia-neko の、ビルドとテストの手順です。作りは [thermon](https://github.com/sluchin/thermon) の `docs/setup.md` と同じです (Docker のイメージ、Gradle、CI)。

## 1. 必要なもの

- Docker (Docker Compose を含む)
- Git

Android Studio、JDK、Android SDK はホストに入れません (Docker のイメージの中にあります)。

## 2. ホストのユーザー ID を環境変数にエクスポートする

生成物 (`build/` など) が root の所有にならないように、コンテナをホストのユーザーで実行します。

```bash
export UID GID=$(id -g)
```

## 3. コマンド

```bash
docker compose build                  # 開発用のイメージを作る (Dockerfile を変えたときも)
docker compose run --rm build         # デバッグ用の APK (app/build/outputs/apk/debug/gaia-neko-<版>-debug.apk)
docker compose run --rm test          # 単体テスト
docker compose run --rm coverage      # core の行と分岐のカバレッジ 100%
docker compose run --rm format        # 整形の確認 (ktlint)
docker compose run --rm format-fix    # 整形して書き換える
docker compose run --rm analyze       # 静的解析 (detekt と Android Lint)
docker compose run --rm docs          # ドキュメント (Dokka). core/build/dokka/html/index.html
docker compose run --rm clean         # 生成物を消す
docker compose run --rm dev           # 開発シェル
```

`docker compose run` には必ず `--rm` を付けます。

### ホストでビルドする (Docker を使わない)

JDK 17 と Android SDK をホストに入れると、Gradle で直接ビルドして、実機に入れられます。通常は Docker でビルドします。

#### Android SDK (cmdline-tools) のインストール

SDK は `~/Android/Sdk` に入れます。

1. JDK 17 を入れます (例: `sudo apt install openjdk-17-jdk`)。JRE だけでは `javac` がなく、ビルドできません。
2. [Android Studio のダウンロードページ](https://developer.android.com/studio#command-line-tools-only) の「Command line tools only」から、Linux 用の `commandlinetools-linux-<版>_latest.zip` をダウンロードします。
3. `cmdline-tools/latest/` の配置になるように展開します。

   ```bash
   mkdir -p ~/Android/Sdk/cmdline-tools
   cd ~/Android/Sdk/cmdline-tools
   unzip ~/Downloads/commandlinetools-linux-*_latest.zip
   mv cmdline-tools latest
   ```

   `~/Android/Sdk/cmdline-tools/latest/bin/sdkmanager` ができれば成功です。

4. ライセンスに同意して、必要なパッケージを入れます。版は `app/build.gradle.kts` の `compileSdk` と `buildToolsVersion` に合わせます。

   ```bash
   export ANDROID_HOME=~/Android/Sdk
   $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager --licenses
   $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "platforms;android-37" "build-tools;37.0.0" "platform-tools"
   ```

   パッケージ名が見つからないときは `sdkmanager --list` で確認します。

5. プロジェクトに SDK の場所を教えます。`local.properties` は `.gitignore` の対象です。ほかの設定が入っていることがあるので、追記します。

   ```bash
   echo "sdk.dir=$HOME/Android/Sdk" >> local.properties
   ```

#### ビルドと実機へのインストール

```bash
./gradlew -Dorg.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64 :app:installDebug
```

- 既定の JDK が 17 でないときだけ、`-Dorg.gradle.java.home` が要ります。
- 署名が違う同じパッケージ (`jp.gaianeko.app`) が端末にあると、`INSTALL_FAILED_UPDATE_INCOMPATIBLE` で失敗します。この場合はアンインストールして入れ直します。
- アンインストールすると、アプリのデータが消えます。端末の旧版が debuggable なら、データを退避して戻せます。

  ```bash
  # 退避 (アンインストールの前)
  adb exec-out run-as jp.gaianeko.app tar cf - databases files shared_prefs > data.tar
  adb uninstall jp.gaianeko.app
  # 入れ直したあとに戻す
  adb shell "run-as jp.gaianeko.app tar xf -" < data.tar
  ```

### ログを見る

アプリのログは、Android の logcat に出ます (`app/src/main/kotlin/jp/gaianeko/app/AppLog.kt`)。タグは機能ごとです (`Adoption`、`Favorites`、`Images`、`Capture`、`Login`、`Session`、`Map`、`Settings`、`Token`)。

```bash
# エミュレータ (Docker) のログを, タグで絞って見る (D はデバッグ以上)
docker compose exec emulator adb logcat -s Adoption:D Favorites:D AndroidRuntime:E
# 実機 (USB でつなぐ) なら
adb logcat -s Adoption:D Favorites:D AndroidRuntime:E
```

- デバッグのログ (`AppLog.d`) は、デバッグ版 (`assembleDebug`) だけで出ます。リリース版では情報 (`AppLog.i`)、警告 (`AppLog.w`)、エラー (`AppLog.e`) だけが出ます。
- アプリが落ちたときの例外は、`AndroidRuntime` のタグで出ます。
- Google Play で公開したら、落ちたときの例外と ANR (応答なし) は、Play Console の「Android Vitals」に集まります (アプリのコードは要りません。利用者が、使用状況と診断情報の送信を許可している端末から、集まります)。リリース版で R8 の難読化を有効にしたら、Play Console に、対応表 (`mapping.txt`) を上げると、例外の場所が読めます。

## 4. AWS の設定

接続先は `local.properties` (コミットしない) か、Gradle のプロパティで渡します。

```properties
# local.properties (リポジトリの直下. .gitignore で無視する)
gaianeko.region=ap-northeast-1
gaianeko.userPoolId=<ユーザープール ID>
gaianeko.clientId=<アプリクライアント ID>
gaianeko.identityPoolId=<ID プール ID>
gaianeko.table=gaia-neko-sightings
gaianeko.bucket=<バケット名>
```

実際の ID をリポジトリに書きません。AWS の準備の手順は [aws_setup.md](aws_setup.md) にあります。

## 5. クラウドのセッション (claude.ai/code)

通常の `docker compose` はプロキシの設定がないため、失敗します。`scripts/cloud-docker.sh build` と `scripts/cloud-docker.sh run <サービス>` を使います (詳しくは `.claude/CLAUDE.md`)。

## 6. CI (GitHub Actions)

push のたびに、`.github/workflows/build.yml` が `build` / `test` / `coverage` / `format` / `analyze` / `docs` を実行します。`build` が成功すると、デバッグ用の APK をアーティファクト `gaia_neko_apk` に保存します (3 日で期限が切れます。Actions の実行の画面からダウンロードできます)。
