PR Aに依存するPR Bのマージ先をPR Aのブランチに指定しておき、先にPR Aをマージ、そのブランチを削除すると、PR Bのマージ先が自動的にmainに切り替わる。
そのようにマージされたPR Bにの差分にはPR Aのコミットは含まれない。


## マージ前

<img width="400px" alt="スクリーンショット 2020-12-12 20 34 25 午後" src="https://user-images.githubusercontent.com/18912/101982891-68840c00-3cba-11eb-8dc9-fd72313955bd.png">
<img width="400px" alt="スクリーンショット 2020-12-12 20 34 27 午後" src="https://user-images.githubusercontent.com/18912/101982894-6de15680-3cba-11eb-9bd5-db54f2eca6be.png">

## 先行PRのマージ後

<img width="400px" alt="スクリーンショット 2020-12-12 20 34 39 午後" src="https://user-images.githubusercontent.com/18912/101982895-6f128380-3cba-11eb-945d-c254d0175969.png">
<img width="400px" alt="スクリーンショット 2020-12-12 20 34 42 午後" src="https://user-images.githubusercontent.com/18912/101982896-7043b080-3cba-11eb-9c88-cd91e16d286a.png">

## 先行PRのブランチ削除後

<img width="400px" alt="スクリーンショット 2020-12-12 20 34 59 午後" src="https://user-images.githubusercontent.com/18912/101982899-75086480-3cba-11eb-9a35-1bd1b5589eaf.png">
<img width="400px" alt="スクリーンショット 2020-12-12 20 35 08 午後" src="https://user-images.githubusercontent.com/18912/101982900-75a0fb00-3cba-11eb-89aa-dd293481fad8.png">

## 後続PRのマージ後

<img width="400px" alt="スクリーンショット 2020-12-12 20 38 06 午後" src="https://user-images.githubusercontent.com/18912/101982903-79cd1880-3cba-11eb-98f3-6da96d814011.png">

差分に含まれるコミットの数が 1 になっているのが重要!

## マージ後のブランチの構造

<img width="480px" alt="スクリーンショット 2020-12-12 20 37 31 午後" src="https://user-images.githubusercontent.com/18912/101982901-776abe80-3cba-11eb-8f5e-fe16fae7f1b6.png">
