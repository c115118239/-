# Temperature Converter（溫度轉換系統）

本專案參考課堂提供的 `javafx-bmi` Maven / JavaFX 專案架構製作，使用 JavaFX 建立深色科技風圖形化介面。

## 功能

- 攝氏（°C）、華氏（°F）、克耳文（K）三種溫標互相轉換
- 一次顯示三種溫標的換算結果
- 檢查空白、非數字及低於絕對零度的輸入
- 自動保存最近 100 筆轉換紀錄
- 重新啟動程式後仍可讀取紀錄
- 清除輸入及清除所有紀錄
- 深色科技風 JavaFX 介面

## 開發環境

- JDK 11 或以上
- Maven
- JavaFX 21.0.9
- NetBeans（建議）

## 專案結構

```text
TemperatureConverter/
├── pom.xml
├── nbactions.xml
├── README.md
└── src/
    └── main/
        ├── java/
        │   ├── module-info.java
        │   └── mis/temperature/
        │       ├── AppTemperature.java
        │       └── Temperature.java
        └── resources/
            └── css/
                └── style.css
```

## 使用 NetBeans 執行

1. 解壓縮專案 ZIP。
2. 開啟 NetBeans。
3. 選擇 `File → Open Project`。
4. 選取 `TemperatureConverter` 資料夾。
5. 等待 Maven 載入 JavaFX 相依套件。
6. 按工具列的 **Run Project** 執行。

請執行整個 Maven 專案，不要對 `AppTemperature.java` 使用 **Run File**。

## 使用 Maven 指令執行

在專案根目錄（`pom.xml` 所在位置）開啟終端機：

```bash
mvn clean javafx:run
```

第一次執行需要網路，Maven 會自動下載 JavaFX 相依套件。

## 溫度換算公式

以攝氏溫度 C 為基準：

- 華氏：F = C × 9 / 5 + 32
- 克耳文：K = C + 273.15
- 攝氏：C = (F - 32) × 5 / 9
- 攝氏：C = K - 273.15

## 紀錄檔

程式執行後會自動建立 `data/history.txt` 保存紀錄。此資料夾不需要手動建立，也已加入 `.gitignore`，避免將個人執行紀錄上傳到 GitHub。

## GitHub

建議 Repository 名稱：`temperature-converter`

上傳本專案所有原始檔案即可；不需要上傳 Maven 產生的 `target/` 資料夾。
