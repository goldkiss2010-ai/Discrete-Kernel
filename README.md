# Discrete Kernels

**Image Operator Atlas — 画像演算子図鑑**

同じ画像を210種類の演算子に通し、出力と数式を見比べられる学習用の図鑑です。微分や平滑化から、数理形態学、ウェーブレット、Max-Plus 演算まで、パラメータや行列の係数を変えて確かめられます。

A bilingual, browser-based atlas of 210 image operators. Compare responses, inspect equations, edit kernels and compose filters. [English quick start](#english-quick-start)

## 使い始める

1. [index.html](./index.html) を開き、GitHub の **Download raw file** から保存します。
2. 保存した HTML をブラウザで開きます。ビルドやサーバーは不要です。
3. 左側で入力画像と「モノクロ / RGB」を選びます。言語は「日本語 / English」で切り替えられます。

画像はブラウザ内で処理します。読み込んだ画像は中央を正方形に切り出し、192 × 192 画素に変換します。

## まず試すなら

### 微分を2回かけると、2階差分と同じになる？

入力を「インパルス」にして、**作成 → 合成** で `central_x` を2回追加します。各段の出力は `raw` のままにして、一覧の `second_x` と比べてください。

格子間隔を1とすると、画像内部での水平方向の係数は次のようになります。

$$
D_x D_x = \frac{1}{4}\begin{bmatrix}1&0&-2&0&1\end{bmatrix}
\qquad
D_{xx}=\begin{bmatrix}1&-2&1\end{bmatrix}
$$

どちらも2階微分を近似しますが、参照する画素の間隔が違います。途中を `clip` にすると負の応答が失われ、さらに結果が変わります。

### カラー写真で色の境界を動かす

RGB で `quant4` → `dilate_disk` → `erode_disk` を合成し、膨張と収縮の半径を変えてみてください。各チャンネルで独立に最大値・最小値を選ぶため、別々の画素から取り出した成分が新しい色を作ることがあります。

## 操作ガイド

| 操作 | できること |
| --- | --- |
| 用途別 / 数学別 | 目的や数学的な性質から探す。同じ演算子が複数の分類に入ることがあります。 |
| 検索 | 演算子ID、日本語・英語の説明、数学用語を空白区切りで検索する。 |
| スイープ | 演算子ごとに代表的な変化をプレビューする。0で基準に戻り、合成の設定は変わりません。 |
| カード詳細 | 数式、係数、注意点を確認する。左右キーで移動し、Escまたは背景クリックで閉じる。 |
| フィルタ設計 | 対応する137種で、生成関数・共通係数・実数行列から適した表示で開く。編集結果は別名の固定行列として保存する。 |
| 合成 | 最大12段。選択した段から新しいフィルタを作成し、その段だけを差し替えられます。 |

### 数値の読み方

- 座標は右が x の正方向、下が y の正方向です。係数行列は原則として相関演算 $C(K,f)(x)=\sum_u K(u)f(x+u)$ に使用します。境界では原則として端の画素を複製します。
- `raw` は演算子の出力をそのまま渡します。定義に絶対値が含まれる場合、その処理は残ります。`clip` は0〜1に制限し、`norm` は全チャンネル・全画素で共通の最大絶対値を使って正規化します。
- 一覧では見やすさのため、絶対値や正規化を使うカードがあります。表示上の明るさだけで応答の倍率を判断せず、各カードの説明も確認してください。
- 学習用の実装例です。離散化、係数の倍率、境界処理などは、他の実装や文献と異なる場合があります。

言語設定と作成したフィルタ・合成は、利用可能な場合にブラウザのローカルストレージに保存します。別のブラウザや端末には同期されません。

## English quick start

Download [index.html](./index.html) using **Download raw file**, then open it in a modern browser. No installation, build or server is required. Choose **English** in the left panel. Images are center-cropped and sampled at 192 × 192 pixels locally.

Try an impulse input and compare two `central_x` stages with `second_x`. Keep the intermediate transfer set to `raw` to preserve signed differences. Use **By math** to explore related operators. **Sweep** changes previews only. Custom filters and chains are stored in the browser when local storage is available.

This is a learning tool. Check each card for scaling, boundary handling and display conventions before comparing results with other implementations.

## License / 権利表記

Copyright © 2026 Bungaku Yokota

オリジナルのコードとドキュメントには [Apache License 2.0](./LICENSE) を適用します。建築プリセットとして HTML に埋め込まれた JPEG 写真は対象外です。写真の再利用・再配布に必要な許諾は本リポジトリでは付与していません。

Original software and documentation are licensed under the [Apache License 2.0](./LICENSE). The embedded Architecture JPEG is excluded. No permission to reuse or redistribute that photograph is granted here. See [NOTICE](./NOTICE).
