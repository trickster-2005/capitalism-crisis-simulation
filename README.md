# 資本主義危機模擬器

用簡化的數字模型，操作馬克思主義的四種危機理論，並附上理論說明與文獻出處。

| 分頁 | 內容 | 主要依據 |
| --- | --- | --- |
| c＋d 積累循環（百人小島） | 過度積累與利潤率趨向下降，60 年逐年模擬，含帳本與大事記；控制項分成機器發展、工人議價、勞動力、資本家行為四組；新增工資份額與實質工資圖、四種投資**門檻模式**（固定、利率＋風險溢酬、債務推升、央行救市）、13 個一鍵實驗 | 《資本論》III 第 13–15、21–23 章；I 第 23 章（英譯第 25 章）；Goodwin (1967)；Minsky (1986) |
| a 比例失調（兩大部類） | 民生業少買機器後的連鎖反應；「先看懂這兩個產業」說明、**拆分不變資本**（原料 vs 固定資本、延後更新、更新潮）、存貨按成本計價與庫存跌價、可點選的逐年解說、6 個一鍵實驗、現實對照 | 《資本論》II 第 8、20–21 章；Tugan-Baranovsky (1894)；Hilferding (1910) |
| b 消費不足（誰來買） | 工資總額、老闆消費與投資方式如何決定賣不掉的商品；新增「老闆實際賺到」與工資的窄門 | 《資本論》III 第 30 章；II 第 20 章；Luxemburg (1913)；Kalecki |
| 實驗指南 | 所有一鍵實驗的怎麼調、會看到什麼（即時計算）、呼應的理論與限制，可直接套用 | 見各實驗 |
| 理論與出處 | 四種理論、**資本的分類**、與其他體系的互動、資本主義的應對、批評、依主題的延伸閱讀與完整書目 | 見下方與頁面內文獻 |

整個模擬器就是一個 `index.html`（中文）加上 `en/index.html`（英文版），不需要安裝或建置，用瀏覽器直接打開即可。頁面右上角可切換中英文與深淺色。

> **English:** an English edition is at [`en/index.html`](en/index.html). Marxist terms follow the standard English translations of *Capital* (Moore & Aveling; Fowkes; Fernbach): surplus-value, labour-power, organic composition of capital, Departments I and II, realization and valorization, the tendency of the rate of profit to fall, counteracting factors, industrial reserve army. Volume I chapters use the English numbering (German numbering in parentheses).

## 理論摘要

四種理論都把危機看成資本循環 M–C…P…C′–M′ 的斷裂：

- **a 比例失調**：各產業產量沒人事先協調，對不上時連鎖減產。均衡條件 I(v+s) = IIc（《資本論》II 第 20 章）。
- **b 消費不足**：工資被壓低，剩餘價值賣不出去（《資本論》III 第 30 章）；馬克思本人在 II 第 20 章第 4 節也批評這種說法。
- **c 過度積累**：勞動人口被雇光後，多投的資本生不出更多剩餘價值（《資本論》III 第 15 章第 3 節）。
- **d 利潤率趨向下降**：機器比重上升，同樣的剩餘價值除以更大的本錢（《資本論》III 第 13–15 章）；是否成立仍有爭論（Okishio 1961；Heinrich 2013）。

這四類的分法出自 Sweezy《資本主義發展論》（1942）等後人整理，馬克思本人沒有寫出完整的危機理論。

### 比例失調的數字從哪裡來

a 分頁的 40c＋10v＋10s（機器業）與 20c＋5v＋5s（民生業），是馬克思在《資本論》II 第 20 章的 4,000c＋1,000v＋1,000s 與 2,000c＋500v＋500s 除以 100。

| 設定 | 來源 |
| --- | --- |
| 兩部類的 c、v、s；機器業產品 ⅔ 賣給自己、⅓ 賣給民生業；每單位 66⅔% c＋16⅔% v＋16⅔% s | 原典：II 第 20 章（第 6、11 節） |
| 剝削率 100%、有機構成 4 | 原典中的計算示例，不是統計數字 |
| 老闆按去年利潤消費、產量每年調整六成、庫存分兩年消化、存貨按成本計價、固定資本比例與延後更新 | 模型假設 |
| c＋d 的工資反應、資本消滅比例、缺工時加速機械化、四種門檻模式 | 模型假設 |
| b 的投資公式 (W/50)^1.5 | 模型假設 |

頁面上每個新數字都標示「原典」或「模型假設」；實驗說明裡的數字一律由程式即時計算。

## 主要文獻

**章號說明：**《資本論》第一卷的章號，中譯本與德文版一致，英譯本不同（德文第 23 章＝英譯第 25 章等）。本專案第一卷以中譯本為準並加註英譯本；第二、三卷各版章號相同。

- Marx, *Capital*, Vol. I (1867), II (1885), III (1894)；[Vol. III Ch. 30](https://www.marxists.org/archive/marx/works/1894-c3/ch30.htm)
- Tugan-Baranovsky, *Industrial Crises in Contemporary England* (1894)
- Hilferding, *Finance Capital* (1910)；[Ch. 16](https://www.marxists.org/archive/hilferding/1910/finkap/ch16.htm)
- Luxemburg, *The Accumulation of Capital* (1913)
- Grossmann, *The Law of Accumulation and Breakdown of the Capitalist System* (1929)；[Ch. 3](https://www.marxists.org/archive/grossman/1929/breakdown/ch03.htm)
- Sweezy, *The Theory of Capitalist Development* (1942)
- Okishio, "Technical Changes and the Rate of Profit," [*Kobe University Economic Review* 7 (1961): 85–99](https://econbiz.de/Record/technical-changes-and-the-rate-of-profit-okishio-nobuo/10002589627)
- Baran & Sweezy, *Monopoly Capital* (1966)
- Goodwin, "A Growth Cycle," in Feinstein (ed.), *Socialism, Capitalism and Economic Growth* (1967)
- Harvey, *The Limits to Capital* (1982)
- Clarke, *Marx's Theory of Crisis* (1994)
- Kliman, *Reclaiming Marx's "Capital"* (2007)
- Heinrich, "Crisis Theory, the Law of the Tendency of the Profit Rate to Fall, and Marx's Studies in the 1870s," [*Monthly Review* 64(11) (2013)](https://monthlyreview.org/product/mr-064-11-2013-04)
- Kliman et al., ["The Unmaking of Marx's Capital"](https://mpra.ub.uni-muenchen.de/48535) (2013)
- Shaikh, *Capitalism: Competition, Conflict, Crises* (2016)
- Marx, *Capital* Vol. II, Ch. 20 [§1](https://www.marxists.org/archive/marx/works/1885-c2/ch20_01.htm), [§6](https://www.marxists.org/archive/marx/works/1885-c2/ch20_02.htm), [§11](https://www.marxists.org/archive/marx/works/1885-c2/ch20_03.htm); Ch. 21 [Scheme a](https://www.marxists.org/archive/marx/works/1885-c2/ch21_02.htm)
- Winternitz, ["The Marxist Theory of Crisis"](https://www.marxists.org/subject/economy/authors/winternitz/1949/marxisttheoryofcrisis.htm) (1949)
- Nakatani & Hagiwara, ["Product Innovation and the Rate of Profit"](https://da.lib.kobe-u.ac.jp/da/kernel/81000911) (1997)
- Jessop, ["Spatial Fixes, Temporal Fixes, and Spatio-Temporal Fixes"](https://www.lancaster.ac.uk/fass/resources/sociology-online-papers/papers/jessop-spatio-temporal-fixes.pdf) (2006)
- Stockhammer, "Financialisation and the Slowdown of Accumulation," [*Cambridge Journal of Economics* 28(5) (2004): 719–741](https://econpapers.repec.org/RePEc:oup:cambje:v:28:y:2004:i:5:p:719-741)
- Caballero, Hoshi & Kashyap, "Zombie Lending and Depressed Restructuring in Japan," [*American Economic Review* 98(5) (2008): 1943–77](https://econpapers.repec.org/RePEc:aea:aecrev:v:98:y:2008:i:5:p:1943-77)
- Beckenbach (2020), [KOBRA, Universität Kassel](https://kobra.bibliothek.uni-kassel.de/handle/123456789/11783)
- FRED Blog, ["Intermediate input dynamics"](https://fredblog.stlouisfed.org/?p=4847)
- OECD, [*Employment Outlook 2018*, Ch. 2](https://www.oecd.org/en/publications/oecd-employment-outlook-2018_empl_outlook-2018-en/full-report/component-6.html); Schreyer & Cho, ["Has the labour share declined? It depends"](https://www.oecd.org/en/publications/has-the-labour-share-declined_2dcfc715-en.html)

完整書目（含批評與非馬克思主義文獻）在頁面的「理論與出處」分頁。附連結的條目已對照線上來源；其餘依通行版本列出，正式引用前請再核對所用版本。

## 在 GitHub Pages 上發布

1. 把 `index.html` 放在 repo 根目錄並 push
2. 到 repo 的 **Settings → Pages**
3. Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save
4. 稍等一兩分鐘，網址會是 `https://<你的帳號>.github.io/<repo 名稱>/`

## 說明

- 單位是「萬元」或「億元」的價值，模型刻意簡化，用來理解各理論的邏輯，不是預測真實經濟。產量調整、投資公式、工資反應等參數是模型的簡化假設，不是出自原典。
- 每一年的計算步驟寫在「c＋d」分頁底部的「模型怎麼算」；已知的模型特性（例如「只有 c」時長期利潤率上升）也寫在該分頁。
- a 分頁的利潤採「存貨按成本計價」，老闆下一年的消費依修正後的利潤計算，所以結果和舊版不同。
- 三個模型（`sectors`、`simulate`、`demand`）都是純函式；一鍵實驗以資料陣列定義，說明文字在執行時由模型計算。
- 字型從 Google Fonts 載入；離線時會改用系統字型，功能不受影響。
- 中英文兩個檔案的模擬程式碼相同、只有文字不同；修改模型時請兩邊一起改。
- 英文版術語對照：剩餘價值 surplus-value、勞動力 labour-power、有機構成 organic composition of capital、剝削率 rate of exploitation（＝剩餘價值率 rate of surplus-value）、第 I／II 部類 Department I / II、價值的實現 realization、價值增殖 valorization、利潤率趨向下降 tendency of the rate of profit to fall、起反作用的因素 counteracting factors、產業後備軍 industrial reserve army、相對過剩人口 relative surplus population、資本集中 centralization of capital。
