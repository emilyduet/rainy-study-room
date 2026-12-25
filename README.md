# 雨夜讀書房｜下雨聲、一盞燈、一隻睡著的貓，陪你讀書、加班、睡覺

> A rainy 3D study room with 11 synthesized ambient sounds (rain on glass, distant thunder, passing metro, purring cat, pencil, faraway piano…), each with its own slider and linked to the scene. Includes a Pomodoro timer that survives tab switching and a sleep timer. No audio files, nothing to install. Made by Claude Opus 5.6.

一間會下雨的 3D 小書房，11 種聲音可以自己調：雨打玻璃、遠遠的雷、捷運經過、貓咪呼嚕、翻書、鉛筆、鋼琴……雨聲拉大，窗外的雨也會變大。內建 25／5、50／10 專注計時和睡眠定時，還有幾乎全黑的「只聽聲音」模式，可以整晚開著。

**直接用（手機、電腦都可以，不用下載、不用註冊）：https://emilyduet.github.io/rainy-study-room/**

影片：https://youtu.be/LEIU5xKxk08

![雨聲拉大，窗外的雨也變大](media/room.jpg)

## 怎麼用

1. 按「開始下雨」。左右拉每一條，就能調那種聲音的大小；直接點房間裡的貓、窗戶、冷氣也可以開關。
2. 不想自己調，到「情境」選一組：考前衝刺、下雨睡覺、深夜加班、頂樓鐵皮屋、貓咪陪讀、對面的鋼琴。自己調好的可以存 3 組。
3. 「專注」選 25／5 或 50／10，也可以自己填分鐘。時間到會用溫柔的聲音提醒，並記下今天專注幾分鐘。
4. 「睡覺」選幾分鐘後慢慢變小聲。
5. 想整晚聽，按「只聽聲音」，不要按鎖定鍵：手機鎖住螢幕後，有些手機（像 iPhone）會停掉網頁的聲音。

| 先看到閃電，雷聲才慢慢到 | 手機直式 |
|---|---|
| ![先看到閃電，雷聲才慢慢到](media/flash.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一個花了 71 分 28 秒，輸出 229,228 個 token，網頁程式 717 行。
- 計時器：自己開 Chrome，把分頁蓋住 60 秒、再整頁凍結 60 秒（網頁最久 60.7 秒沒有跑），只差 0.009 秒；旁邊放的「每秒減一」倒數慢了 60.6 秒。
- 整頁關掉 10 秒再打開，剩下的時間差 0.0 秒；時間到會自動換成休息，並記下專注 2.00 分鐘。
- 把真正送到喇叭的聲音錄下來：11 種全部開到最大，破音 0 點，整體 -19.6 LUFS。
- 「只聽聲音」模式 3 秒畫 0 格動畫，聲音照放。
- 手機 390x844、電腦 1920x1080 整個流程走一遍：0 個錯誤。
- 還沒測過：真的手機鎖螢幕、整晚耗電和發燙、iPhone Safari。聲音只量過數字。雨打玻璃每 43 秒有一部分會重複。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **一開始的凍結測試根本沒測到**：測試工具沒有真的讓網頁睡著，連最笨的「每秒減一」倒數都只差 0.5 秒。多放一個對照組才發現，改成自己開 Chrome 重測。
- **第 1 版的貓像貝果**：看了截圖才發現，重做一隻有臉、有腳的。
- **雨聲像電視沒訊號**：不用雜訊，先算幾千顆雨滴，疊成 37 秒和 43 秒兩層，再加陣風和水滴。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動示範，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個網頁
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
