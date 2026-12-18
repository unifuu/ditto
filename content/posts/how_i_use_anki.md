---
title: How I Use Anki
desc: "對於 Anki 的一些新嘗試..."
date: 2026-12-17
---

## Situation

最近重新重視語言的學習 從 A6 筆記本轉回 [[Anki]] 來背單詞
重新審視之前的 [[Anki]] 使用方法 發現效率其實非常低
在背的那幾天能記住 過一段時間基本又全部忘記了

所以在嘗試找出一套更加有效率的方法
現在還在實踐階段 但是覺得明顯比以前要有效
先記錄下來 之後再作改進

下面是我當下的 [[Anki]] 的 decks:

- 🇺🇸 English
- 🇯🇵 Japanese
- 💻 Devs
- 💬 Prompts

## Vocabulary Cards

### From Passive Recognition to Active Recall

#### Old Method

比如 `hinder` 這個單詞
**Front:** `hinder`
**Back:**
```
Meaning:
Hinder means to slow down, interfere with, or make it harder for someone or something to make progress.

Examples:
Heavy snow and high winds hindered their journey.
```

舊方法的問題是非常被動 每次都是看到 `hinder` 這個單詞再去想它的意思
因為每次複習其實只是匆匆過一遍 可能在背的前兩日還能勉強記住
例子也最多過一次 根本沒有記住
如無意外 不用一週 基本又忘記了
所以發現這種方法的效率其實很低

#### New Method

<img src="/images/how_i_use_anki/2026-12-18T04-49-21-335Z.png" width="350" alt=""><img src="/images/how_i_use_anki/2026-12-17T07-43-25-306Z.png" width="350" alt="">

新的方法是一開始可能根本不知道要填什麼
首先經過自己的思考 去想一下最近學了什麼詞
有時想到了另外一個最近學的 但是完全不適合這個 blank 的單詞
之後繼續想 其實這個思考的過程已經是一次有效的複習了

基本上第一次都是要直接顯示答案
之後有了印象 第二次就可以從腦中檢索出來
而且還是按照實際使用的例子來記 也能順便將例子記起來

### Language Consistency

我試過用 英中/英日/英英 三種模式來解釋和記憶英文單詞

- **英中**: 感覺有母語干擾 雖然意思很明瞭 但是總是覺得效果不佳 不知道具體原因
- **英日**: 試過想順便也複習日語 就設置了英日的模式 雖然也能明白意思 但是總有一種說不出的感覺 可能是切換語言導致額外的能量消耗? 總感覺有點疲倦感
- **英英**: 反而覺得是最適合自己的模式 雖然解釋中有可能存在一些不認識的單詞 導致不能說是 100% 明白整段解釋 但是基本能明白當前單詞的意思

這個沒有具體深究 反正就是完全按照感覺來
Btw 同理 日文的單詞就是 **日日** 模式

## Beyond Vocabulary

[[Anki]] 除了用作背單詞之外 最近也開始嘗試其他的用途
用於技術概念的學習和自己英文語法的訂正

### Devs Deck

現在每天都在看技術資料 發現有很多還不太熟悉的術語
寫了很多筆記在 [[Obsidian]] 但是發現基本不會逐條去讀
另外 雖然能明白基本意思 但是再深入探究下去 就發現自己說不出個所以然

突然發現其實有些技術概念的學習也類似於背單詞
的確有些技術 雖然明白意思
但是一時間卻說不出什麼時候或者什麼場合可以使用

所以就突發奇想 把這些概念也做成 [[Anki]] cards 來複習

目前主要從以下幾個角度來設計 cards:

- **What:** 它是什麼 與其他類似概念有什麼區別
- **Why:** 為什麼它會存在 有哪些 trade-offs
- **When:** 什麼時候應該使用 適用於什麼場景
- **Where:** 可以在哪些系統或架構中使用
- **How:** 怎麼使用

<img src="/images/how_i_use_anki/2026-12-18T04-57-45-730Z.png" width="350" alt="">
<img src="/images/how_i_use_anki/2026-12-18T04-59-29-801Z.png" width="350" alt="">

Cards 的正面有點類似面試題 但是在想辦法減輕一些嚴肅感
變成一些小 quiz 的形式 甚至配合一些 tips 來幫助思考
這個還在實踐中 不知道效果如何

### Prompts Deck

為什麼有這個 Deck?  
主要是因為自己基本都是用英文來對 AI 進行指示或提問

每次重新看自己的 prompts 總是發現有單複數或者時態上的錯誤
甚至有些單詞的用法也是錯誤的
每次發現了 都有想重新修改一次 prompts 的衝動
因為每次輸入的時候 目標是完成任務 
關注點不在語法 基本都是在犯重複的錯誤
並且也沒有針對這個特意去改進

這裡引用自己之前寫的一篇感想文章 [[Count Corrections, Not Hours]]
**學習的效果取決於發現並訂正了多少個錯誤**
這個正是對於這個原則的實踐

這些問題需要通過訂正才能有所改進 所以又想到借助 [[Anki]] 來改正
但是不可能每次都讓 AI 指出我的英文錯誤
在作業的時候 英文錯了都沒有所謂 不會因此打斷自己的作業

之後再讓 [[Muse]] 去查看我的 chat history
針對我的語法錯誤來幫我製作 [[Anki]] cards
讓我直接面對自己寫過的錯誤句子 並且當場訂正

Cards 主要由以下三個部分組成:
- **Purpose:** 當時想要做什麼 或者想要表達什麼
- **Attempt:** 保留自己的原文 包括 `plz` 和 `gimme` 這些個人用語習慣
- **Tips:** 提示哪裡存在錯誤 但是絕對不直接給出答案

<img src="/images/how_i_use_anki/2026-12-18T04-56-20-556Z.png" width="350" alt="">
<img src="/images/how_i_use_anki/2026-12-18T04-56-45-521Z.png" width="350" alt="">

重點不是閱讀 AI 訂正後的句子 而是讓自己重新思考 並且親自訂正自己的錯誤

## Workflow with AI

### Collecting Learning Materials

目前自己主要通過兩種方式來記錄單詞:
1. 用 Campus A6 筆記本 jot down 一些突然遇到又無法直接複製的單詞 比如從影片或者遊戲中看到的單詞
2. 其他可以直接複製的單詞 就用 [[Apple Reminders]] 來記錄

而技術概念則來自平時閱讀的技術資料 基本都記錄在 [[Obsidian]]
而英文語法錯誤則來自自己與 AI 的 chat history

### Automated Card Generation

不再手動製作 cards 所以為 [[Muse]] 寫了幾個 skills:
- `anki-vocab-cards`: 將單詞製作成填空的 cards
- `anki-dev-cards`: 將技術概念製作成 What/Why/When/Where/How 的 cards
- `anki-prompts-cards`: 將自己的英文錯誤製作成 Purpose/Attempt/Tips 的 cards

這些 skills 都放在公開的 `agent-skills` repository
如果想修改製作 cards 的規則 只需要修改相應的 skill 文件  
下次使用這些 skills 時 無論是哪個 agent 都可以按照新的規則來製作 cards

