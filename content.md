下面我把 **你需要補上的 OverlayFS「容器刪掉就乾淨」這部分講解**，
完整整合進 **Docker 核心技術三件套：Namespace / Cgroups / OverlayFS** 的整套說明。

這一份就是你教學時可直接照著講的版本。
包含白話 → 工程師版本 → 指令示範 → 最後總結（學生最容易懂）。

---

# 🟦 Docker 核心技術（完整版統整）

> **Docker = Namespace（隔離） + Cgroups（限制） + OverlayFS（分層檔案系統）**
> 這三個技術加起來，讓 Docker 能跑出「輕量、乾淨、不污染主機、不會被玩壞」的容器。

---

# ① Namespace：隔離

### 📌 核心概念

> **Namespace = 把世界切成一間一間獨立房間。**
> 每個容器都覺得自己有：

* 自己的 processes（PID namespace）
* 自己的檔案系統（Mount namespace）
* 自己的網路（NET namespace）
* 自己的 hostname（UTS namespace）
* 自己的 IPC 資源（IPC namespace）

### 📘 工程師版

Linux namespace 類型：

| Namespace | 隔離內容                       |
| --------- | -------------------------- |
| PID       | process ID                 |
| NET       | IP、port、網路設備               |
| MNT       | 檔案系統 mount 點               |
| UTS       | hostname                   |
| IPC       | shared memory / semaphores |
| USER      | UID/GID                    |
| CGROUP    | cgroups 本體                 |

→ 這讓 container 看起來像「一台獨立 Linux」。

---

# ② Cgroups：限制

### 📌 核心概念

> **Cgroups = 控管每個容器能用多少 CPU / RAM / I/O。**
> 避免容器把主機資源吃光。

### 🧪 實例

限制記憶體：

```bash
docker run --memory=256m ubuntu
```

限制 CPU：

```bash
docker run --cpus=1 nginx
```

→ Docker 是用 Linux cgroup v2 實作。

---

# ③ OverlayFS：分層檔案系統（最重要補充已加入）

Docker 的 OverlayFS 一共有：

層名	是否可寫	內容	屬於誰？
lowerdir	❌ 不可寫	image 的檔案	Image
upperdir	✔ 可寫	使用者寫入或修改的檔案	Container
workdir	✔ 暫存區	複製 / 覆蓋時的工作位置	Docker 用，不給你用
merged	✔ 可寫	使用者看到的最終檔案系統	給你「看到與操作」
rootfs	-	指 image 裡的 root filesystem	image 的內容來源

### 📌 最白話版本

> **Image 是講義原稿（唯讀）。
> Container 是在原稿上放透明膠片寫字（可寫）。
> 你改的都在膠片上（upper layer）。
> 把 container 丟掉 = 膠片丟掉 → 原稿完全沒被改過。**

### 📌 為什麼容器刪掉就「乾淨」？

因為：

* Image 層（lowerdir）永遠是唯讀的
* Container 的修改都放在 upperdir

刪 container = 刪 upper layer
→ image 還是原本那份乾淨的版本
→ 不會污染任何東西

### 📘 工程師版（OverlayFS 結構）

OverlayFS 的目錄關係：

```
lowerdir/   # Docker image layers (唯讀)
upperdir/   # 容器修改層 (可寫)
workdir/    # overlayfs 用的工作目錄
merged/     # container 實際看到的檔案系統 (掛載點)
```

行為：

* 修改檔案 → 會從 lowerdir copy-up 到 upperdir，再修改
* 新增檔案 → 直接寫 upperdir
* 刪除檔案 → upperdir 建 whiteout 隱藏 lowerdir
* 刪掉 container → upperdir 整個被刪除

→ **image 永遠不會被容器污染**。

---

# ④ 三者如何一起構成容器

你可以用這張邏輯結構講給學生聽：

| 技術        | 目的        | 容器的哪個特性來自這裡？           |
| --------- | --------- | ---------------------- |
| Namespace | 隔離不同容器的世界 | 為什麼容器裡看起來像一台獨立 Linux？  |
| Cgroups   | 資源限制      | 為什麼某容器吃不了主機全部 CPU？     |
| OverlayFS | 分層檔案系統    | 為什麼 image 小、共享、刪容器就乾淨？ |

總結：

> **Namespace → 把世界切開
> Cgroups → 限制每個世界的大小
> OverlayFS → 用分層讓每個世界共享底層、快速又不會污染**

這三個加起來才叫「Docker 容器」。

---

# ⑤ 課堂可做的真實 DEMO（配合補充內容）

---

## DEMO1：namespace 隔離（PID）

容器內：

```bash
docker run -it --name ptest ubuntu bash
ps aux
```

host 上：

```bash
ps aux | grep ubuntu
```

→ PID 不同 → namespace 生效

---

## DEMO2：cgroups 限制

啟動限制 RAM：

```bash
docker run -it --memory=128m ubuntu
```

跑吃 RAM 程式會被 OOM kill。

---

## DEMO3：OverlayFS 行為（最重要補充示例）

啟動 container：

```bash
docker run -it --name overlay-test ubuntu
touch /hello.txt
exit
```

刪掉 container：

```bash
docker rm overlay-test
```

再跑新的：

```bash
docker run -it ubuntu
ls /
```

➡ `/hello.txt` 消失
➡ **證明：修改全在 upper layer，刪掉容器就清乾淨**

---

# 🟩 最終總結（你課堂要講的金句）

> **Docker 容器不是虛擬機。
> 它是 Linux 的 namespace 做隔離、cgroups 做資源限制、overlayFS 做分層。
> 所有修改都在容器上層，刪掉容器 = 丟掉修改 → Image 永遠乾淨。**

這句講完，學生會完全搞懂「image 與 container 的差別」。

---

如果你願意，我可以把這整份轉成：

✔ PPT 投影片大綱
✔ 一頁式教學圖（圖示版）
✔ 口語講稿版本（你課堂直接照念）

你需要哪個版本？


了解，你的意思是要我 **把你過去問過的所有 Docker 錯誤，用「PPT 的形式」重新整理**，並且是下面這種結構：

👉 **錯誤 ➜ 原因 ➜ 解法（含指令）**
👉 適合直接放進簡報（結構清楚、元素明確）
👉 中文、條列式、技術內容準確

下面我會先 **完整產生 PPT 內容大綱（逐頁內容）**，
你如果要，我可以再把它 **轉成可下載的 .pptx 或 Google Slides 格式**。

---

# 📘 **《Docker 常見錯誤大全：錯誤 → 原因 → 解法》PPT 全套內容（可直接複製做簡報）**

---

# 🟦 **封面頁**

**Docker 常見錯誤大全**
**錯誤 → 原因 → 解法（含指令）**
適用：Windows / WSL2 / Linux / Docker Desktop / compose

---

# 🟧 **Page 1 — 安裝階段錯誤：DISM Error 12006**

### ❗ **錯誤訊息**

```
Failed to install feature VirtualMachinePlatform with exit code 12006
DISM failed. No operation was performed.
```

### 🛠 **原因**

* Windows 映像檔（CBS）損壞
* 無法啟用「VirtualMachinePlatform」或「WSL2」
* Windows Update 檔案殘破
* 權限不足

### ✅ **解法**

1. 以管理員執行 PowerShell：

   ```powershell
   dism /online /cleanup-image /restorehealth
   sfc /scannow
   ```
2. 強制啟用虛擬化功能：

   ```powershell
   dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all
   dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all
   ```
3. 確認 BIOS 已啟用 Virtualization（VT-x / AMD-V）
4. 重開機後重新安裝 Docker Desktop

---

# 🟦 **Page 2 — Docker Desktop 顯示 Running 但 CLI 不動**

### ❗ **症狀**

* Docker Desktop 是綠燈
* 但 `docker ps` / `docker run` 卡住

### 🛠 **原因**

* Docker Engine 在 WSL2 中 Crash
* WSL2 distribution 未啟動
* 防毒阻擋 dockerd

### ✅ **解法**

1. 重啟 WSL2

   ```powershell
   wsl --shutdown
   ```
2. 重啟 Docker Desktop
3. 檢查 Docker Engine 狀態：

   ```bash
   docker info
   ```
4. 在 Windows Defender 加入 docker-desktop whitelist

---

# 🟧 **Page 3 — Cannot connect to Docker daemon**

### ❗ **錯誤**

```
Cannot connect to the Docker daemon
Is the docker daemon running?
```

### 🛠 **原因**

* Docker Engine 未啟動
* WSL2 啟動失敗
* 權限不足

### ✅ **解法**

```powershell
# 重新啟動 Docker 和 WSL
wsl --shutdown
Restart-Service com.docker.service
```

---

# 🟦 **Page 4 — WSL2/虛擬化相關錯誤**

### ❗ **錯誤類型**

* WSL2 未安裝
* Hyper-V 相關模組未啟用
* 系統提示 Virtualization not enabled

### 🛠 **原因**

* BIOS 未開啟虛擬化
* Windows Feature 未開啟

### ✅ **解法**

1. 啟用 Windows 功能：

   ```powershell
   dism /online /enable-feature /featurename:VirtualMachinePlatform
   dism /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux
   ```
2. 進 BIOS：
   **Intel VT-x** / **AMD-V** ➜ Enabled

---

# 🟧 **Page 5 — docker run 容器無法啟動（秒退）**

### ❗ **現象**

* `docker ps` 看不到容器
* 一執行就關掉

### 🛠 **原因**

* CMD / ENTRYPOINT 錯誤
* 必要目錄不存在
* port 已被佔用

### ✅ **解法**

1. 看 log：

   ```bash
   docker logs <容器名稱>
   ```
2. 清除舊容器：

   ```bash
   docker rm -f <name>
   ```
3. 改變 port：

   ```bash
   docker run -p 8080:80 ...
   ```

---

# 🟦 **Page 6 — Dockerfile COPY 失敗 / 路徑錯誤**

### ❗ **錯誤**

```
COPY failed: file not found
```

### 🛠 **原因**

* build context（`.`）內並沒有該檔案
* 路徑相對位置錯誤
* Windows 斜線格式誤用

### 🧠 **技術重點：build context**

Docker build **只能看得到**你 build 時指定的目錄（通常是 `.`）

### ✅ **解法**

確認資料夾結構：

```
project/
  Dockerfile
  app.py
  requirements.txt
```

並確保：

```bash
docker build -t myapp .
# “.” 必須是 Dockerfile 所在資料夾！
```

---

# 🟧 **Page 7 — docker build 找不到 Dockerfile**

### ❗ **訊息**

```
unable to prepare context: context must be a directory: file ('Dockerfile')
```

### 🛠 **原因**

* Dockerfile 檔名拼錯（大小寫錯誤）
* 存在路徑不正確
* 有副檔名（Dockerfile.txt）

### ✅ **解法**

* 應為：**Dockerfile**（無附檔名、大小寫正確）
* 應放在 build context 相同目錄：

```
/project/
  Dockerfile
```

---

# 🟦 **Page 8 — docker-compose depends_on 以為能「等待 Ready」**

### ❗ **迷思**

> depends_on = 等另一個容器就緒後才啟動

### ❌ 這是錯的

`depends_on:` **只保證啟動順序，不保證可用性**

### 🛠 **原因**

服務可能啟動了，但：

* port 還沒 ready
* browser 還沒啟動完（changedetection.io 就會遇到）
* DB 還沒 listen

### ✅ **解法**

使用健康檢查（官方推薦）：

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:3000"]
  interval: 10s
  timeout: 3s
  retries: 3
```

然後：

```yaml
depends_on:
  playwright-chrome:
    condition: service_healthy
```

---

# 🟩 **Page 9 — changedetection.io 連不到 Playwright**

### ❗ **錯誤」

UI 出現：
`Browser connection failed: ECONNREFUSED ws://playwright-chrome:3000`

### 🛠 **原因**

* sockpuppetbrowser 尚未 ready
* port 3000 未正常暴露（sockpuppet 沒有 ports，而是內部服務）
* compose network 延遲

### ✅ **解法**

1. 先檢查 browser container 是否 running：

   ```bash
   docker logs playwright-chrome
   ```
2. 使用健康檢查（如上一頁）
3. 在 changedetection 加大超時時間 → UI 設定內有 Browser Timeout

---

# 🟦 **Page 10 — Volumes 路徑無效（Windows 常見）**

### ❗ **現象**

* 你問過 changedetection 資料「沒有真的存到 ./data」

### 🛠 **原因**

* compose 執行目錄錯誤
* `./data` 其實被映射到「其他資料夾」
* Windows 路徑大小寫不一致

### ✅ **正確做法**

確保 docker-compose.yml 與 data 在同一層：

```
project/
  docker-compose.yml
  data/
```

執行：

```bash
docker compose up -d
```

不要在別的目錄執行，不然 `./data` 指向錯地方。

---

# 🟥 **Page 11 — Linux GPU / Jetson Docker 問題（你問很多次）**

### ❗ **錯誤**

> darknet GPU isn't used
> cuda not found
> illegal instruction (core dumped)

### 🛠 **原因**

* Jetson 必須使用 **NVIDIA L4T Base image**
* 不能用普通 CUDA image
* 未使用 nvidia runtime

### ✅ **解法**

啟用 GPU：

```bash
docker run --runtime=nvidia --gpus all ...
```

Jetson 必用：

* `nvcr.io/nvidia/l4t-base:r35.4.1`
* 或 jetson-inference 官方 image

---

# 🟩 **Page 12 — Docker DNS / pull timeout**

### ❗ **錯誤**

* `docker pull` 卡住
* github / apt 不能連網

### 🛠 **原因**

* Docker Desktop 的 DNS resolver 崩潰
* 公司網路阻擋 port 53 / 443

### ✅ **解法**

修改 Docker DNS：

Docker Desktop → Settings → Docker Engine：

```json
{
  "dns": ["8.8.8.8", "1.1.1.1"]
}
```

---

# 🟦 **Page 13 — 容器 shell 無法執行（bash not found）**

### ❗ **錯誤**

```
docker exec -it <container> bash
bash not found
```

### 🛠 **原因**

* alpine / scratch image 沒有 bash

### ✅ **解法**

改用 sh：

```bash
docker exec -it <container> sh
```

---

# 🟩 **Page 14 — 結語：Debug 心法**

### 🧠 **Docker Debug 守則**

1. **先 logs 再 google**

   ```bash
   docker logs <container>
   ```
2. **確認 network**
3. **檢查 volume 實際位置**
4. **容器啟動＝不代表服務 ready**
5. **永遠用最小指令重現問題**

---

# 📌 你接下來可以選擇：

### ✔（A）要我幫你把這份 PPT **做成 .pptx（可下載）**

👉 我會用乾淨簡單的深藍主題 + icon + 版面配置

### ✔（B）要我做成 **Google Slides（雲端，直接分享連結）**

### ✔（C）要我優化成 **2 小時 Docker 課專用「教學簡報」**

（含動畫、逐頁話術）

你要哪一種？


太好了，你現在正進入 **Docker 基礎指令的練習期**，我會把你需要練習的所有指令分成 8 大組，每組都有：

✔ 指令用途
✔ 什麼情況會用到
✔ 最像的真實場景比喻
✔ 建議你自己在電腦上做的「實際練習流程」

只要照這份跑完，你的 Docker 基礎等級會直接達到「能教別人」。

---

# 🔥 **你要練習的全部指令（一次全掌握）**

```
docker images
docker pull
docker run
docker ps
docker ps -a
docker stop
docker rm
docker rmi
docker exec
docker build
docker login
docker push
```

下面我會照「推薦的練習順序」來教你練。

---

# 🟩 **第一組：查看 image（映像檔）**

## 1️⃣ `docker images`

**用途：** 列出目前電腦上的 Image
**比喻：** 你的「安裝包收藏櫃」
**何時用：** 想知道已經下載過哪些 Image

### ✔ 練習（立即做）：

```bash
docker images
```

你的螢幕會顯示：

```
REPOSITORY    TAG     IMAGE ID      SIZE
nginx         latest  xxxxx         187MB
```

---

# 🟦 **第二組：下載 image**

## 2️⃣ `docker pull <image>`

**用途：** 從 Docker Hub 下載 image
**比喻：** App Store 下載 App
**何時用：** 想要使用別人做好的 Image

### ✔ 練習：

```bash
docker pull nginx:latest
docker pull redis:latest
```

再看：

```
docker images
```

---

# 🟨 **第三組：建立 container（最重要）**

## 3️⃣ `docker run`

**用途：** 启动一个容器
**比喻：** 打開 App → 這時候才開始用
**何時用：** 想讓 Image「跑起來」

### ✔ 教你最最常用的 run：

#### 🎯 例 1：前台跑（能看到日誌）

```bash
docker run nginx
```

#### 🎯 例 2：後台跑（加 -d）

```bash
docker run -d --name test-nginx -p 8888:80 nginx
```

**一定要練 port 映射（-p 本機:容器）**

---

# 🟫 **第四組：查看 container 狀態（誰活著？誰死了？）**

## 4️⃣ `docker ps`

顯示「正在執行」的容器

## 5️⃣ `docker ps -a`

顯示「全部容器（包含已停止）」

### ✔ 練習：

```bash
docker ps
docker ps -a
```

你會看到：

```
test-nginx   Up 10 seconds
```

---

# 🟥 **第五組：停止 & 刪除 container**

## 6️⃣ `docker stop <container>`

→ 把容器關掉（但不刪）

## 7️⃣ `docker rm <container>`

→ 直接刪除

### ✔ 最標準流程練習：

```bash
docker stop test-nginx
docker rm test-nginx
docker ps -a
```

你應該看到他消失。

---

# 🟧 **第六組：刪除 image**

## 8️⃣ `docker rmi <image>`

**用途：** 把 image 從硬碟刪掉
**比喻：** 刪掉安裝檔，但不代表正在用的 App 停止
（Container 才是在跑的 App）

### ✔ 練習：

1. 先刪容器（必要）

```bash
docker rm -f test-nginx
```

2. 再刪 image

```bash
docker rmi nginx:latest
```

---

# 🟪 **第七組：進入 container（修改檔案／實作 OverlayFS）**

## 9️⃣ `docker exec -it <container> bash`

→ 進入容器內部（黑箱裡面）

### ✔ 練習

1. 先跑一個 nginx：

```bash
docker run -d --name webtest -p 8888:80 nginx
```

2. 進去：

```bash
docker exec -it webtest bash
```

3. 修改首頁：

```bash
cd /usr/share/nginx/html
echo "Hello Docker Test" > index.html
exit
```

4. 用瀏覽器確認變更：

👉 [http://localhost:8888](http://localhost:8888)

5. 刪掉容器後變更會消失：

```bash
docker rm -f webtest
docker run -d --name webtest -p 8888:80 nginx
```

這就是：
**Upper Layer 隨 container 消失 → image 乾淨不變**

---

# 🟧 **第八組：建立自己的 image**

## 🔟 `docker build`

### ✔ 建立你的第一個 image

建立資料夾：

```
mkdir docker-test
cd docker-test
```

建立 `Dockerfile`：

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

建立 `index.html`：

```html
<h1>Hello! My first Docker build!</h1>
```

build：

```bash
docker build -t myweb:v1 .
```

跑：

```bash
docker run -d -p 9999:80 --name myweb myweb:v1
```

開：[http://localhost:9999](http://localhost:9999)

---

# 🟦 **第九組：上傳到 Docker Hub**

## 1️⃣1️⃣ `docker login`

```bash
docker login
```

## 1️⃣2️⃣ `docker push`

```bash
docker tag myweb:v1 <你的帳號>/myweb:v1
docker push <你的帳號>/myweb:v1
```

---

# 🟩 **完整練習順序（你可以照這樣跑完一輪）**

### ✔ Step 1 — 查 image

```
docker images
```

### ✔ Step 2 — 拉 image

```
docker pull nginx
docker pull redis
```

### ✔ Step 3 — 跑 container

```
docker run -d --name web1 -p 8888:80 nginx
```

### ✔ Step 4 — 查 container

```
docker ps
docker ps -a
```

### ✔ Step 5 — 停止 + 刪除

```
docker stop web1
docker rm web1
```

### ✔ Step 6 — 刪 image

```
docker rmi nginx
```

### ✔ Step 7 — exec 進去容器

```
docker run -d --name web2 -p 8888:80 nginx
docker exec -it web2 bash
```

### ✔ Step 8 — 修改 file → overlayFS 示範

```
echo "modified" > /usr/share/nginx/html/index.html
```

### ✔ Step 9 — 建立自己的 image

```
docker build -t myweb:v1 .
docker run -d -p 9999:80 myweb:v1
```

### ✔ Step 10 — login/push

```
docker login
docker push <帳號>/myweb:v1
```

---

# 🎯 想要我幫你做成「30 分鐘練習腳本」嗎？

（每一步包含預期畫面、錯誤示範、學生練習題）

或你想要我出一份 **Docker 指令測驗？（含答案）**
你可以選擇：
1️⃣ 練習腳本
2️⃣ 指令測驗
3️⃣ 圖解版（含 OverlayFS 圖）

你想要哪個？


下面我會用 **從 0 到會寫 docker-compose.yml** 的方式來教你：

# 🎯 你將學會

1. docker-compose.yml 的寫作規則（語法 & 結構）
2. 必要的欄位、可選欄位
3. 如何從「需求」→「變成 compose 檔」
4. 寫一份完整的示範 compose（含多容器、自動重啟、volumes、環境變數）
5. 最後給你一份「Compose 寫作模板」
   （你以後照著填空就能寫任何 compose）

---

# 🟦 一、docker-compose.yml 是什麼語法？

compose 用的語法叫 **YAML（YAML Ain’t Markup Language）**

它有幾個基本規則：

### ✔ 規則 1：**不用大括號、括號，全靠縮排**

像 Python 一樣靠縮排表示層級。

### ✔ 規則 2：冒號後接子屬性

```
services:
  nginx:
    image: nginx
```

### ✔ 規則 3：列表（list）用「-」開頭

```
ports:
  - "8080:80"
  - "443:443"
```

### ✔ 規則 4：字串可加可不加引號

但遇到特殊符號建議加引號。

---

# 🟩 二、docker-compose.yml 的基本結構（非常重要）

你只要記這個模板，就能看懂任何 compose：

```
version: "3.8"

services:
  <服務名1>:
    image: <映像檔>
    container_name: <容器名稱>
    ports:
      - "<本機port>:<容器port>"
    environment:
      - KEY=value
    volumes:
      - "<本機資料夾>:<容器資料夾>"
    depends_on:
      - <另一個服務>
    restart: unless-stopped

  <服務名2>:
    ...
```

上面就是整個語法的全部核心。

---

# 🟧 三、所有常用欄位解釋（你以後要教學生的）

## 🔹 services:

定義整個系統有幾個容器（服務）。

## 🔹 image:

啟動容器要使用的 Docker Image 名稱（來自 Docker Hub 或自己 build）。

## 🔹 container_name:

自訂容器名稱，方便管理。

## 🔹 ports:

把容器的 port 映射到本機。

格式：

```
"<本機port>:<容器port>"
```

例：

```
5000:5000
```

## 🔹 environment:

環境變數，用來設定容器內部行為。

例：

```
- TZ=Asia/Taipei
- API_KEY=12345
```

## 🔹 volumes:

資料持久化、掛載本機資料夾到容器。

格式：

```
<本機資料夾>:<容器資料夾>
```

例：

```
./data:/var/lib/mysql
```

## 🔹 restart:

容器重啟策略：

| 設定             | 意義               |
| -------------- | ---------------- |
| no             | 不自動重啟            |
| always         | 不管怎樣都重啟          |
| unless-stopped | 只有你手動 stop 才不會重啟 |

🟢 **最常用：unless-stopped**

## 🔹 depends_on:

指定啟動順序。

例：

```
depends_on:
  - db
```

---

# 🟨 四、「需求 → Compose」示範案例（學會這個就會寫檔案）

假設你要：

* 跑一個網頁監測系統（changedetection）
* 它需要瀏覽器（playwright）
* 要保存資料
* 要自動重啟
* 兩個容器要互相連線

那你就會變成：

```
services:
  changedetection:
    image: dgtlmoon/changedetection.io:0.51.3
    ports:
      - "5000:5000"
    environment:
      - PLAYWRIGHT_DRIVER_URL=ws://playwright-chrome:3000
    volumes:
      - ./changedetection-data:/datastore
    depends_on:
      - playwright-chrome
    restart: unless-stopped

  playwright-chrome:
    image: dgtlmoon/sockpuppetbrowser:latest
    environment:
      - SCREEN_WIDTH=1920
      - SCREEN_HEIGHT=1024
    restart: unless-stopped
```

你剛給我的檔案，就是這個邏輯的高級版。

---

# 🟦 五、寫 compose 檔的標準流程（你以後照這樣寫最不會錯）

## 📌 Step 1：想清楚要啟動「哪些服務」

例如：
nginx、db、redis、playwright、changedetection…

## 📌 Step 2：每個服務需要什麼？

* image?
* port?
* volume?
* env?
* depends_on?
* restart?

## 📌 Step 3：開始寫

照著下列模板放進去：

---

# 🟩 六、通用模板（超實用）

把這份 copy 下來，你幾乎可以寫所有 docker-compose.yml：

```
version: "3.8"

services:

  <服務A>:
    image: <image-name>
    container_name: <container-name>
    ports:
      - "<本機port>:<容器port>"
    environment:
      - KEY=value
      - ANYTHING=foo
    volumes:
      - "<主機資料夾>:<容器資料夾>"
    depends_on:
      - <服務B>
    restart: unless-stopped

  <服務B>:
    image: <image-name>
    ports:
      - "xxxx:xxxx"
    environment:
      - KEY=value
    restart: unless-stopped
```

---

# 🟪 七、最重要：**docker-compose.yml 的核心不是語法，而是思路**

### 你真正需要的三個觀念：

---

## **🎯 観念 1：compose 就是「描述你的系統結構」**

不像 `docker run` 一次跑一個
compose 可以一次跑整套系統（多容器）

---

## **🎯 観念 2：每個 service 就是一個「獨立容器」**

compose 幫你管理：

* 網路
* port 映射
* 重啟策略
* volume 掛載
* 容器之間的 DNS

---

## **🎯 観念 3：compose 自帶一個預設 network**

你在檔案中寫的：

```
ws://playwright-chrome:3000
```

這之所以可以連線成功，是因為：

> **compose 自動幫你把所有 service 放在同一個私有網路**
> **service 名稱 = hostname**

不需要你手動建網路，也不需要 IP。

---

# 🎉 八、你現在已經會寫 compose 了

如果你願意，我可以幫你：

### ✔ 把你現在的 changedetection compose 改成「教學版（含註解）」

### ✔ 幫你出 10 題「docker-compose 手寫測驗題」

### ✔ 做成 PPT（15 頁）讓你直接上課用

### ✔ 幫你做「docker run → compose」轉換教學（很常考）

你想要哪個？
