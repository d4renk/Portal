# GitHub Actions Secrets（模板）

这是一个本地辅助模板，用于生成并复制 GitHub Actions 工作流所需的值。
请用你本地生成的值替换占位内容，然后粘贴到 GitHub：
Settings -> Secrets and variables -> Actions -> New repository secret。

需要的 secret 名称：
- GOOGLE_SERVICES_JSON
- SIGN_KEYSTORE_BASE64
- SIGN_KEYSTORE_PASSWORD
- SIGN_ALIAS
- SIGN_KEY_PASSWORD

## 1) Google Services 配置（Firebase）

如果你使用 Firebase，把 `google-services.json` 放到 `app/google-services.json`，
然后执行：

```bash
base64 -w 0 app/google-services.json
```

将输出粘贴到 `GOOGLE_SERVICES_JSON` secret。

## 2) Android 签名 keystore（Release）

生成一个新的 keystore（示例）：

```bash
keytool -genkeypair -v \
  -keystore keystore.jks \
  -alias portal_release \
  -keyalg RSA -keysize 2048 -validity 10000
```

然后进行 base64 编码：

```bash
base64 -w 0 keystore.jks
```

将输出粘贴到 `SIGN_KEYSTORE_BASE64`。

其他 secrets 用你上面设置的值：
- SIGN_KEYSTORE_PASSWORD：keystore 密码
- SIGN_ALIAS：alias（示例：portal_release）
- SIGN_KEY_PASSWORD：key 密码

## 3) 复制清单（自行填入）

```
GOOGLE_SERVICES_JSON=...
SIGN_KEYSTORE_BASE64=...
SIGN_KEYSTORE_PASSWORD=...
SIGN_ALIAS=...
SIGN_KEY_PASSWORD=...
```
