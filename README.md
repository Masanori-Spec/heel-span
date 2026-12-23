# HeelSpan｜足を滑らせずに、何ピクセル進める？

[配布ZIPをダウンロード](./HeelSpan-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 方式・比較・検証（配布ZIP内: `docs/evidence.md`） · [MIT](LICENSE)

横向きの歩行アニメで、左足が接地している間は2px、右足の間は4px進むと、足は地面にぴったり止まります。ゲーム側で**合計8px**進めたい場合は？等速で動かすと左足が着地点から2pxずれます。絵を描き直さず、キャラクター全体のX位置を **0 → 1 → 3 → 5 → 8** にすると、両足のずれは最大1px。これ以上小さくできないことも説明します。

**使う:** ZIPを展開して index.html（配布ZIP内: `index.html`） を開いてください。サンプルを編集して「計算」を押すと、比較グラフ・各コマのX座標・足の着地点からのずれ・制約の根拠が表示されます。オフラインで動作し、入力を送信・保存しません。

- `stride 8`：最初から最後までの水平移動量
- `step 0 3`：あるコマから次のコマまで、キャラ全体を右に0～3px動かしてよい。コマ間の数だけ順に書く。左向きは負数
- `plant left 0 6 5 4`：0～2コマで同じ足の同じ点を接地させる。その点をキャラに固定した座標系で測ったX座標が順に6、5、4。着地時のワールドXを基準に最大ずれを測る

CSVの各コマの可能範囲は、ほかのコマと自由に組み合わせられません。実際に使える一組が `root_x` です。Godot向けには .tres も出力できます。Godot 4 の AnimationLibrary に追加し、アニメーションのルートを対象のNode2Dにしてください。**X座標は0からの絶対値**として再生します。既存のワールド位置に足したい場合は、移動用の子Node2Dに適用してください。Yには触れません。

## CLI

Node 18以降。インストール・依存ライブラリなし。リダイレクト先には新しいファイル名を指定してください。

    node cli.js examples/pier.txt
    node cli.js examples/pier.txt --json
    node cli.js examples/pier.txt --csv > my-track.csv
    node cli.js examples/pier.txt --godot 12 > my-track.tres
    node --test tests/core.test.js tests/ui.test.js

画像から足を自動検出するツールではありません。対象は手動で測った水平1軸・整数座標・離散コマです。絵柄、上下方向の動き、関節、描かれていない中間時刻、ループの継ぎ目は検証しません。
