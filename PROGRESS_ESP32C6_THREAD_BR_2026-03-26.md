# ESP32-C6 Thread Border Router 進度報告（2026-03-26）

## 專案目標
- 目標板：ESP32-C6
- 目標功能：刷入 Espressif 官方 `examples/basic_thread_border_router`，作為 Single-Chip Thread Border Router。
- 使用情境：Thread <-> Wi-Fi 網路橋接，供 Home Assistant 後續管理 Matter-over-Thread 裝置。

## 今日已完成
1. 取得官方原始碼
- 已完成 `esp-thread-br` 專案下載（含 submodule）。
- 已確認範例路徑：`examples/basic_thread_border_router`。

2. 建立 ESP-IDF 環境
- 在 Windows 安裝 ESP-IDF 工具鏈與 Python 環境。
- 初始安裝版本為 IDF v5.4，後續切換至專案建議版本 IDF v5.5.2。

3. 鎖定正確目標晶片
- 已執行 `idf.py set-target esp32c6`。
- 已確認編譯器切換為 RISC-V 工具鏈（riscv32-esp-elf）。

4. 錯誤定位與修正
- 問題 A：`ot_examples_common` 路徑錯誤
  - 原因：IDF 版本不相容（v5.4 與專案相依不一致）。
  - 處理：升級到 v5.5.2 並重新同步 submodules。
- 問題 B：Windows 中文路徑導致 `idf.py` 編碼錯誤（cp950）
  - 原因：專案位於含中文目錄，輸出解析時發生 UnicodeEncodeError。
  - 處理：改用純英文路徑 `C:\ThreadBR\...`。
- 問題 C：Windows 路徑長度限制（WinError 206）
  - 原因：Component Manager 解壓相依套件時超過系統路徑長度限制。
  - 現況：已定位根因，需啟用 Long Paths 後重開機再編譯。

## 目前阻塞點（唯一）
- 系統登錄值 `LongPathsEnabled` 仍為 `0`。
- 建議先改為 `1` 後重開機，否則編譯時會持續在 `esp-serial-flasher` 等相依包解壓階段失敗。

## 明天到公司可直接執行步驟
> 先用系統管理員 PowerShell

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f
git config --global core.longpaths true
```

- 完成後務必重新開機。

> 開機後一般 PowerShell

```powershell
cd C:\ThreadBR\esp-thread-br\examples\basic_thread_border_router
call C:\Espressif\esp-idf\export.bat
idf.py set-target esp32c6
idf.py menuconfig
```

### menuconfig 需設定
- `Example Connection Configuration`
- `Wi-Fi SSID`
- `Wi-Fi Password`

> 建置與燒錄（COM 埠二選一）

```powershell
idf.py build
idf.py -p COM9 -b 460800 flash monitor
```

若 COM9 失敗，再改：

```powershell
idf.py -p COM10 -b 460800 flash monitor
```

## 預期成功判斷
- `build` 完成且產生韌體映像。
- `flash` 成功，`monitor` 可看到 Border Router 啟動 log。
- 可透過 CLI/Web 進一步確認 Thread 網路啟動與 Wi-Fi 連線狀態。

## 備註
- 本報告對應操作時間：2026-03-26 22:50:26。
- 若明日仍有編譯錯誤，請保留第一個 error 前後 80~120 行 log 供快速定位。
