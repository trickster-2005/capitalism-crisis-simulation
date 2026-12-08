# 資本主義危機模擬器

用簡化的數字模型，操作馬克思主義的四種危機理論，並附上理論說明與文獻出處。

| 分頁 | 內容 | 主要依據 |
| --- | --- | --- |
| c＋d 積累循環（百人小島） | 過度積累與利潤率趨向下降，60 年逐年模擬，含帳本與大事記 | 《資本論》III 第 13–15 章；I 第 23 章；Goodwin (1967) |
| a 比例失調（兩大部類） | 民生業少買機器後的連鎖反應，比較「立刻減產」與「賭一把」 | 《資本論》II 第 20–21 章；Tugan-Baranovsky (1894)；Hilferding (1910) |
| b 消費不足（誰來買） | 工資總額、老闆消費與投資方式如何決定賣不掉的商品 | 《資本論》III 第 30 章；II 第 20 章；Luxemburg (1913) |
| 理論與出處 | 四種理論、與其他體系的互動、資本主義的應對、批評與完整書目 | 見下方與頁面內文獻 |

整個模擬器就是一個 `index.html`（中文）加上 `en/index.html`（英文版），不需要安裝或建置，用瀏覽器直接打開即可。頁面右上角可切換中英文與深淺色。

> **English:** an English edition is at [`en/index.html`](en/index.html). Marxist terms follow the standard English translations of *Capital* (Moore & Aveling; Fowkes; Fernbach): surplus-value, labour-power, organic composition of capital, Departments I and II, realization and valorization, the tendency of the rate of profit to fall, counteracting factors, industrial reserve army. Volume I chapters use the English numbering (German numbering in parentheses).

## 理論摘要

四種理論都把危機看成資本循環 M–C…P…C′–M′ 的斷裂：

- **a 比例失調**：各產業產量沒人事先協調，對不上時連鎖減產。均衡條件 I(v+s) = IIc（《資本論》II 第 20 章）。
- **b 消費不足**：工資被壓低，剩餘價值賣不出去（《資本論》III 第 30 章）；馬克思本人在 II 第 20 章第 4 節也批評這種說法。
- **c 過度積累**：勞動人口被雇光後，多投的資本生不出更多剩餘價值（《資本論》III 第 15 章第 3 節）。
- **d 利潤率趨向下降**：機器比重上升，同樣的剩餘價值除以更大的本錢（《資本論》III 第 13–15 章）；是否成立仍有爭論（Okishio 1961；Heinrich 2013）。

這四類的分法出自 Sweezy《資本主義發展論》（1942）等後人整理，馬克思本人沒有寫出完整的危機理論。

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

完整書目（含批評與非馬克思主義文獻）在頁面的「理論與出處」分頁。附連結的條目已對照線上來源；其餘依通行版本列出，正式引用前請再核對所用版本。

## 在 GitHub Pages 上發布

1. 把 `index.html` 放在 repo 根目錄並 push
2. 到 repo 的 **Settings → Pages**
3. Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save
4. 稍等一兩分鐘，網址會是 `https://<你的帳號>.github.io/<repo 名稱>/`

## 說明

- 單位是「萬元」或「億元」的價值，模型刻意簡化，用來理解各理論的邏輯，不是預測真實經濟。產量調整、投資公式、工資反應等參數是模型的簡化假設，不是出自原典。
- 每一年的計算步驟寫在「c＋d」分頁底部的「模型怎麼算」。
- 字型從 Google Fonts 載入；離線時會改用系統字型，功能不受影響。
- 中英文兩個檔案的模擬程式碼相同、只有文字不同；修改模型時請兩邊一起改。
- 英文版術語對照：剩餘價值 surplus-value、勞動力 labour-power、有機構成 organic composition of capital、剝削率 rate of exploitation（＝剩餘價值率 rate of surplus-value）、第 I／II 部類 Department I / II、價值的實現 realization、價值增殖 valorization、利潤率趨向下降 tendency of the rate of profit to fall、起反作用的因素 counteracting factors、產業後備軍 industrial reserve army、相對過剩人口 relative surplus population、資本集中 centralization of capital。
