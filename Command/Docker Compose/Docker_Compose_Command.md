# Docker Compose 常用指令速查表



## 1. 啟動與完整重啟 (Up & Recreate)



* **標準背景啟動**（若無容器則建立，有則啟動）：

  ```bash

  docker compose up -d

  ```



* **完整重啟（推薦：更新程式碼、`.env` 或 `appsettings.json` 時使用）**：

  *(重新建置映像檔並強制銷毀重建容器)*

  ```bash

  docker compose up -d --build --force-recreate

  ```



* **拉取最新遠端映像檔並重建容器**（適用於使用 Docker Hub 等外部 Image）：

  ```bash

  docker compose pull && docker compose up -d --force-recreate

  ```



* **無快取完全重新建置**（遇到 Dockerfile 快取導致設定未更新時使用）：

  ```bash

  docker compose build --no-cache

  docker compose up -d --force-recreate

  ```



---



## 2. 停止與清理 (Stop & Down)



* **單純重新啟動服務程序**（不重建容器，不重新載入 `.env`）：

  ```bash

  docker compose restart

  ```



* **僅停止容器**（保留容器與網路狀態）：

  ```bash

  docker compose stop

  ```



* **停止並移除容器與內部網路**（最乾淨的重置前置動作）：

  ```bash

  docker compose down

  ```



* **徹底清除（包含移除匿名/具名 Volumes 資料卷，請謹慎使用）**：

  ```bash

  docker compose down -v

  ```



---



## 3. 查詢容器清單與狀態 (List & Status)



* **列出目前正在運行的容器**：

  ```bash

  docker compose ps

  ```



* **列出所有容器（包含已停止、錯誤退出的容器）**：

  ```bash

  docker compose ps -a

  ```



* **僅列出所有服務名稱 (Service Name)**：

  ```bash

  docker compose ps --services

  ```



* **僅列出容器 ID**：

  ```bash

  docker compose ps -q

  ```



---



## 4. 除錯、日誌與進入容器 (Logs & Exec)



* **即時追蹤所有服務的日誌 (Logs)**：

  ```bash

  docker compose logs -f

  ```



* **查看特定服務的最後 100 行日誌**：

  ```bash

  docker compose logs -f --tail=100 <service_name>

  ```



* **進入運行中的容器終端機 (Bash / Sh)**：

  ```bash

  docker compose exec <service_name> bash

  # 若容器內無 bash（如 Alpine 映像檔），改用 sh：

  docker compose exec <service_name> sh

  ```



* **檢查容器內的環境變數是否更新成功**：

  ```bash

  docker compose exec <service_name> env

  ```



* **檢查容器內的設定檔內容（例如 `appsettings.json`）**：

  ```bash

  docker compose exec <service_name> cat /app/appsettings.json

  ```



---



## 5. 進階實用技巧



* **針對「單一特定服務」進行重建與重啟（不影響資料庫等其他服務）**：

  ```bash

  docker compose up -d --build --force-recreate --no-deps <service_name>

  ```



* **不在專案目錄下時，指定 `docker-compose.yml` 路徑執行**：

  ```bash

  docker compose -f /path/to/docker-compose.yml ps

  ```



* **驗證 `docker-compose.yml` 與 `.env` 合併後的最終設定結果**：

  ```bash

  docker compose config

  ```