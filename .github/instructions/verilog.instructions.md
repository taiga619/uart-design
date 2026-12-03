---
applyTo: "rtl/*.v"
---
- リセットは非同期でLow有効（rst_n）。always @(posedge clk or negedge rst_n) の形にする
- クロックに同期する always の中の代入は、<=（ノンブロッキング） を使う