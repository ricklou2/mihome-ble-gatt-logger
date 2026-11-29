# Mi Home BLE GATT Logger

**Languages:** [English](#english) | [简体中文](#简体中文) | [繁體中文](#繁體中文)

---

## English

An **LSPosed/Xposed module** that injects into the Mi Home app (`com.xiaomi.smarthome`) and logs all BLE GATT traffic to a file, without relying on logcat. It records connection and service discovery, reads and writes, subscriptions, device responses, and the intermediate values of encryption/decryption and key derivation.

- Requires a rooted device with LSPosed/Xposed; the module scope is set to the Mi Home app.
- Read-only: it does not modify parameters, block traffic, or forge any request.
- Log file: `/data/data/com.xiaomi.smarthome/files/ble_gatt.log` (root required to read).

### Purpose

It was used to reverse-engineer the BLE protocol of the Mi Temperature and Humidity Monitor Pro (LYWSD02MMC) on the author's own device — capturing full GATT request/response text, the key-derivation inputs of the authenticated session, and the AES-CCM key, nonce, ciphertext and plaintext of the encrypted channel.

### Artifacts

| File | Size | MD5 |
|---|---:|---|
| bins/ble-gatt-logger.apk | 23,510 B | `564e54bc33cf9a6fced4ff53ad62207a` |

### Install

```bash
adb install bins/ble-gatt-logger.apk
```

Enable the module in LSPosed with the scope set to Mi Home, then force-stop and reopen Mi Home. Read the log with:

```bash
adb shell su -c cat /data/data/com.xiaomi.smarthome/files/ble_gatt.log
```

### Repository layout

```
bins/   Prebuilt module APK
src/    Full Android project source archive
```

### License and terms

Licensed under the MIT License — see [LICENSE](LICENSE). Terms: [DISCLAIMER.md](DISCLAIMER.md). Use only on your own device and accounts for lawful research and testing; never use it to capture another person's data or credentials.

---

## 简体中文

一个 **LSPosed/Xposed 模块**，注入米家 App（`com.xiaomi.smarthome`），把全部 BLE GATT 流量写入文件，不依赖 logcat。记录连接与服务发现、读写、订阅、设备响应，以及加解密中间值和密钥派生过程。

- 需要已 root 并安装 LSPosed/Xposed，模块作用域设为米家 App。
- 只读不改：不修改参数、不阻断流量、不伪造请求。
- 日志文件：`/data/data/com.xiaomi.smarthome/files/ble_gatt.log`（需 root 读取）。

### 用途

用于在作者自己的设备上逆向小米温湿度计 Pro（LYWSD02MMC）的 BLE 协议——抓取 GATT 请求与响应完整原文、认证会话的密钥派生输入，以及加密通道的 AES-CCM key、nonce、密文与明文。

### 产物

| 文件 | 大小 | MD5 |
|---|---:|---|
| bins/ble-gatt-logger.apk | 23,510 B | `564e54bc33cf9a6fced4ff53ad62207a` |

### 安装

```bash
adb install bins/ble-gatt-logger.apk
```

在 LSPosed 中启用模块并勾选作用域「米家」，然后强制停止并重新打开米家。读取日志：

```bash
adb shell su -c cat /data/data/com.xiaomi.smarthome/files/ble_gatt.log
```

### 仓库结构

```
bins/   预编译模块 APK
src/    完整安卓工程源码包
```

### 许可证与条款

采用 MIT 许可证，见 [LICENSE](LICENSE)；使用条款见 [DISCLAIMER.md](DISCLAIMER.md)。仅可在你自己的设备与账号上用于合法研究和测试，不得用于抓取他人的数据或凭证。

---

## 繁體中文

一個 **LSPosed/Xposed 模組**，注入米家 App（`com.xiaomi.smarthome`），把全部 BLE GATT 流量寫入檔案，不依賴 logcat。記錄連線與服務探索、讀寫、訂閱、裝置回應，以及加解密中間值和密鑰派生過程。

- 需已 root 並安裝 LSPosed/Xposed，模組作用域設為米家 App。
- 唯讀不改：不修改參數、不阻斷流量、不偽造請求。
- 紀錄檔：`/data/data/com.xiaomi.smarthome/files/ble_gatt.log`（需 root 讀取）。

### 用途

用於在作者自己的裝置上逆向小米溫濕度計 Pro（LYWSD02MMC）的 BLE 協議——擷取 GATT 請求與回應完整原文、認證工作階段的密鑰派生輸入，以及加密通道的 AES-CCM key、nonce、密文與明文。

### 產物

| 檔案 | 大小 | MD5 |
|---|---:|---|
| bins/ble-gatt-logger.apk | 23,510 B | `564e54bc33cf9a6fced4ff53ad62207a` |

### 安裝

```bash
adb install bins/ble-gatt-logger.apk
```

在 LSPosed 中啟用模組並勾選作用域「米家」，然後強制停止並重新開啟米家。讀取紀錄：

```bash
adb shell su -c cat /data/data/com.xiaomi.smarthome/files/ble_gatt.log
```

### 倉庫結構

```
bins/   預編譯模組 APK
src/    完整安卓專案原始碼封存
```

### 授權條款與條件

採用 MIT 授權條款，見 [LICENSE](LICENSE)；使用條款見 [DISCLAIMER.md](DISCLAIMER.md)。僅可在你自己的裝置與帳號上用於合法研究和測試，不得用於擷取他人的資料或憑證。

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
