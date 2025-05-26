`botocore.exceptions.ProfileNotFound: The config profile (yoshinsh) could not be found`  
このエラーは、**AWS CLIやBoto3で指定したプロファイル（ここでは`yoshinsh`）が見つからない**場合に発生します。

---

## 原因
- プロファイル`yoshinsh`が`~/.aws/credentials`または`~/.aws/config`に定義されていない。
- スペルミスや環境変数`AWS_PROFILE`の設定ミス。

---

## 解消方法

### 1. プロファイルの定義を確認・追加

`~/.aws/credentials` または `~/.aws/config` ファイルを開いて、  
`[yoshinsh]` セクションがあるか確認してください。

#### 例：`~/.aws/credentials`
```ini
[yoshinsh]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY
```

#### 例：`~/.aws/config`
```ini
[profile yoshinsh]
region = ap-northeast-1
output = json
```

**なければ、上記のように追加してください。**

---

### 2. プロファイル名のスペルを確認

- `yoshinsh` のスペルが合っているか確認してください。
- コマンドやスクリプトで `--profile yoshinsh` のように指定している場合、名前が一致しているか確認。

---

### 3. `aws configure`コマンドでプロファイルを作成

```bash
aws configure --profile yoshinsh
```
- 対話形式でアクセスキーなどを入力し、プロファイルを作成できます。

---

### 4. 環境変数の確認

もし環境変数でプロファイルを指定している場合は、  
`AWS_PROFILE`の値が正しいか確認。

```bash
echo $AWS_PROFILE
```
- 必要なら
  ```bash
  export AWS_PROFILE=default
  ```
  などで変更可能。

---

### 5. IAMロール利用の場合

EC2インスタンスに**IAMロール**がアタッチされていれば、  
`--profile`指定や`AWS_PROFILE`環境変数は不要です。  
プロファイル指定を外して実行してください。

---

## まとめ

1. `~/.aws/credentials`や`~/.aws/config`に`[yoshinsh]`プロファイルがあるか確認・追加
2. プロファイル名やスペルの確認
3. `aws configure --profile yoshinsh`で新規作成
4. 環境変数`AWS_PROFILE`の確認
5. IAMロール利用時はプロファイル指定を外す
