# 化學勢實驗室｜混合與自旋分解

熱統計物理一的互動模擬。從相同的濃度起伏出發，探索降溫為何會讓某些起伏放大、另一些衰減，以及化學勢梯度如何決定 A 的流向。

**[線上開啟模擬器](https://pingscientist.github.io/Simulator-Chemical-Potential/)** · **[下載單檔 HTML](https://raw.githubusercontent.com/PingScientist/Simulator-Chemical-Potential/main/spinodal-lab.html)** · **[閱讀兩頁專題報告](reports/化學勢-專題報告.pdf)**

下載 `spinodal-lab.html` 後可直接用瀏覽器離線開啟。CSS、JavaScript 與公式使用的 MathML 都在同一個檔案內。

## 快速開始

1. 保留預設中波（m = 3）與試驗組溫度 0.80 T<sub>c</sub>。對照組固定在 1.20 T<sub>c</sub>。
2. 先看自由能曲率與波幅預測，再按「開始模擬」或「推進 20」。
3. 在濃度、化學勢與通量剖面間切換，比較同一位置的濃度起伏和流向。
4. 保持試驗組溫度不變，改選短波（m = 8），看看界面能如何抑制起伏。
5. 在驗證表對照解析增長率、量測增長率、平均組成與近似靜止判據。

| 條件 | 觀察結果 |
| --- | --- |
| 1.20 T<sub>c</sub>，中波 | 起伏衰減，濃度回到近乎均勻。 |
| 0.80 T<sub>c</sub>，中波 | 起伏放大，在 t = 240 時濃度極值約為 0.150 與 0.850。 |
| 0.80 T<sub>c</sub>，短波 | 起伏衰減，濃度回到近乎均勻。 |

## 模型與驗證

模擬採一維、等溫、週期邊界的二元混合物。規則溶液自由能包含混合項與界面項。交換化學勢為自由能對組成的變分，通量滿足 J = −M ∂μ/∂x。守恆有限差分用相鄰格面的通量更新濃度。

報告列出高低溫及長短波的預測與實測，並用均勻場的零通量、平均組成守恆、自由能變化及網格加密檢查結果。模擬時間與讀值均使用約化單位。近似靜止的判讀以所觀察的時間區間為準。

- [可運作的單檔模擬器](spinodal-lab.html)
- [兩頁 PDF 報告](reports/化學勢-專題報告.pdf) 與 [LaTeX 原稿](reports/latex/main.tex)
- [圖表數據](reports/latex/data/)
- [課程講義《Chemical potential》](261113_chemical_potential.pdf) 第 16–20 頁

## GitHub Pages

網站從 `main` 分支的根目錄發布。`index.html` 將首頁導向 `spinodal-lab.html`，空白的 `.nojekyll` 讓 GitHub Pages 直接提供靜態檔案。推送到 `main` 後，部署狀態可從儲存庫的 **Actions** 查看。

[線上報告 PDF](https://pingscientist.github.io/Simulator-Chemical-Potential/reports/%E5%8C%96%E5%AD%B8%E5%8B%A2-%E5%B0%88%E9%A1%8C%E5%A0%B1%E5%91%8A.pdf) · [GitHub Pages 發布來源說明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
