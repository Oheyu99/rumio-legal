# Rumio

## 隐私政策

生效日期：2026 年 12 月 27 日

适用于 iPhone、iPad、Mac 与 Apple TV 上的 Rumio。

### 1. 我们收集什么

Rumio 没有自建账号。开发者不收集你的观影记录、搜索历史、服务器地址或个人身份信息。

### 2. 数据存在哪里

服务器登录令牌和自定义 AI 服务的 API 密钥保存在本机，通常存入系统钥匙串。连接服务器时，对应的登录信息会发送给该服务器。使用自定义 AI 服务时，API 密钥会发送给该服务。使用 HTTP 地址时，连接不加密。开启「同步服务器」后，登录令牌还可能存入你的 iCloud。

播放偏好保存在本机。诊断日志也只保存在本机，会自动隐藏服务器地址、令牌和文件名，只有你主动发送时开发者才会收到。

### 3. iCloud 同步

「自动同步设置」和「同步服务器」是两个独立的开关，默认关闭。前者同步外观、导航、播放和字幕等偏好，不包含服务器地址和登录令牌。后者会把服务器地址、名称、用户名和相关标识存入你的 iCloud。登录令牌可能存入 iCloud 钥匙串和 iCloud 私有数据库的加密字段，也可能保存到你的其他设备。同步的服务器列表没有单独的密码字段。如果旧地址里写有账号或密码，它们可能随地址同步。关闭开关不会删除已同步的数据。开发者无法访问你的 iCloud。

在 Apple TV 上开启「同步服务器」后，Rumio 可能从你的 iCloud 私有数据库取得登录令牌，并存入本机钥匙串。选择 iCloud 里的服务器后，请核对地址，再输入密码登录。

你可以在设置里关闭同步，或从 iCloud 删除服务器信息。删除时会移除服务器列表，并尝试清除私有数据库里对应的登录令牌。私有数据库可能保留不含令牌的空记录，iCloud 钥匙串里的登录令牌和各设备上已保存的登录不会随之删除。

### 4. 你的媒体服务器与第三方服务

播放、搜索和续播时，设备直接连接你添加的 Emby、Jellyfin 或 Plex 服务器，并把播放进度等信息发送给该服务器。

使用弹幕服务或自定义 AI 接口时，设备会直接向相应服务发送完成请求所需的信息，例如片名、季集或字幕文本，并受该服务的隐私政策约束。

在 iPhone 和 iPad 上用 Plex 账号登录时，设备直接连接 plex.tv 完成登录并获取服务器列表，请求附带随机生成的应用标识，受 Plex 的隐私政策约束。

开发者不会收到以上数据。

### 5. 购买

订阅与买断由 Apple 处理，开发者无法看到你的支付信息。

### 6. 政策更新

政策有变化时会更新本页和生效日期。

### 7. 联系我们

custo20008@gmail.com

---

## Privacy Policy

Effective December 27, 2026

Applies to Rumio on iPhone, iPad, Mac, and Apple TV.

### 1. What we collect

Rumio has no account system of its own. The developer does not collect your watch history, searches, server addresses, or personal information.

### 2. Where data is stored

Server sign-in tokens and API keys for custom AI services are stored on this device, usually in the system keychain. When you connect to a server, its sign-in information is sent to that server. When you use a custom AI service, its API key is sent to that service. Connections to HTTP addresses are not encrypted. If you turn on Sync Servers, sign-in tokens may also be stored in your iCloud.

Playback preferences stay on your device. Diagnostic logs also stay there, with server addresses, tokens, and file names hidden automatically. The developer receives them only if you send them.

### 3. iCloud sync

Sync Settings Automatically and Sync Servers are separate switches, and both are off by default. The first syncs preferences such as appearance, navigation, playback and subtitles, but not server addresses or sign-in tokens. The second stores server addresses, names, usernames and related identifiers in your iCloud. Sign-in tokens may be stored in iCloud Keychain and in encrypted fields of your private iCloud database, and may also be saved on your other devices. The synced server list has no separate password field. If an older address contains a username or password, it may sync as part of the address. Turning a switch off does not delete data that has already synced. The developer cannot access your iCloud.

If you turn on Sync Servers on Apple TV, Rumio may get sign-in tokens from your private iCloud database and store them in the keychain on that Apple TV. After choosing a server from iCloud, check the address, then enter your password to sign in.

You can turn sync off in Settings, or delete server information from iCloud. Deleting removes the server list and tries to clear the matching sign-in tokens from your private database. The private database may keep empty records that contain no token. Sign-in tokens in iCloud Keychain, and sign-ins already saved on your devices, are not deleted.

### 4. Your media servers and third-party services

When you browse, search, and play, your device connects directly to the Emby, Jellyfin, or Plex servers you add and sends them information such as playback progress.

When you use a danmaku service or a custom AI endpoint, your device sends the information needed for the request, such as titles, episode numbers or subtitle text, directly to that service, subject to its privacy policy.

When you sign in with a Plex account on iPhone or iPad, your device connects directly to plex.tv to sign in and get your server list. Requests include a randomly generated app identifier. Plex’s privacy policy applies.

The developer does not receive any of this data.

### 5. Purchases

Subscriptions and one-time purchases are handled by Apple. The developer cannot see your payment details.

### 6. Changes

We will update this page and the effective date when the policy changes.

### 7. Contact

custo20008@gmail.com
