# ESP8266 Google Sheets 資料上傳

大學時期（2024 年）ESP8266 / ESP32 IoT 課程作業的一部分，依主題自總覽 repo 拆分整理。把溫濕度、超音波測距與紅外線障礙偵測資料，透過 Google Apps Script 上傳到 Google Sheets 做紀錄。

> 所有 Wi-Fi 帳密、LINE Notify token、Google Apps Script ID 都已移除並改為佔位符，使用前請換成自己的設定，**不要把真實密碼或 token commit 進版控**。
> 總覽與完整學習路徑見 [esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)。

## 包含的 sketch

| 作業 | 功能 | 主要函式庫 | 備註 |
|---|---|---|---|
| [8266Google_Sheet](sketches/8266Google_Sheet/8266Google_Sheet.ino) | DHT 溫濕度上傳 Google Sheets | DHT sensor library | DHTPin=14；Apps Script 以 GAS_ID 指定 |
| [8266_ultrasonic_sheets](sketches/8266_ultrasonic_sheets/8266_ultrasonic_sheets.ino) | 超音波測距上傳 Sheets + LINE 通知 | TRIGGER_WIFI、TRIGGER_GOOGLESHEETS、TridentTD_LineNotify | Trig=0、Echo=2；程式未呼叫 LINE.setToken，通知可能無法送出 |
| [8266_infrared_sheets](sketches/8266_infrared_sheets/8266_infrared_sheets.ino) | 紅外線障礙偵測上傳 Sheets + LINE 通知 | TRIGGER_WIFI、TRIGGER_GOOGLESHEETS、TridentTD_LineNotify | 障礙感測腳位 16 |

## 使用方式

1. 安裝 Arduino IDE，並在「開發板管理員」安裝 ESP8266 開發板套件，選擇對應開發板（例如 NodeMCU / Wemos D1 mini）。
2. 依索引表安裝需要的函式庫（第三方函式庫未隨附，請從 Arduino 函式庫管理員或官方 GitHub 取得）。
3. 打開 sketch，把佔位符換成自己的設定：
   - `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD`：Wi-Fi 名稱與密碼
   - `YOUR_LINE_NOTIFY_TOKEN`：LINE Notify token（見下方終止服務提醒）
   - `YOUR_GOOGLE_APPS_SCRIPT_ID`：Google Apps Script 部署 ID（Sheets 上傳用）
4. 依各 sketch 註解與索引備註接線（腳位以程式碼常數為準），上傳後開 Serial Monitor（多數為 115200）看 IP 與讀值。

## 安全與服務提醒

- 不要把真實 Wi-Fi 密碼、token、Apps Script ID 寫死後公開上傳；本 repo 已全數改為佔位符。
- **LINE Notify 已於 2025-03-31 終止服務**：含 LINE Notify 的作業目前無法直接運作，需改用其他通知方式（例如 LINE Messaging API、Telegram Bot、Discord Webhook 等）並改寫通知段落。

## 相關 repo

- 總覽：[esp8266-iot-coursework](https://github.com/alexkung19-glitch/esp8266-iot-coursework)（全部 20 支作業索引與學習路徑）
