**PR BがPR Aに依存する場合に、PR Bのマージ先としてPR Aのブランチに指定しておきます。**

その後レビュアによって、先にPR Aをマージ、そのブランチを削除すると、PR Bのマージ先が自動的にmainに切り替わります。
このようにマージされたPR Bの差分にはPR Aのコミットは含まれません。

削除を忘れちゃった場合は https://github.com/akm/github_project_sandbox/wiki/依存するPRのマージで先行PRのブランチの削除を忘れちゃった場合 にあるような状態になってしまいます。そうなると面倒なので[ブランチの自動的削除](https://docs.github.com/ja/free-pro-team@latest/github/administering-a-repository/managing-the-automatic-deletion-of-branches) を設定した方が良さそうです。

以下、実際に実行してみた記録です。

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

<img width="598" alt="スクリーンショット 2020-12-12 21 26 44 午後" src="https://user-images.githubusercontent.com/18912/101983835-c4ea2a00-3cc0-11eb-9811-714dc3b0c9bd.png">
