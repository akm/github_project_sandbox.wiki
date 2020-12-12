https://github.com/akm/github_project_sandbox/wiki/依存するPRのマージ を行おうとしたが、先行PRのブランチの削除を忘れちゃった場合、は以下のようになる。

## PR作成前のブランチの構造

<img width="598" alt="スクリーンショット 2020-12-12 21 24 31 午後" src="https://user-images.githubusercontent.com/18912/101983793-8a808d00-3cc0-11eb-9337-1ec8617d1739.png">

## マージ前のPR

<img width="400px" alt="スクリーンショット 2020-12-12 21 12 40 午後" src="https://user-images.githubusercontent.com/18912/101983581-5f496e00-3cbf-11eb-92a1-f7aaffbf50f9.png">
<img width="400px" alt="スクリーンショット 2020-12-12 21 12 43 午後" src="https://user-images.githubusercontent.com/18912/101983586-62445e80-3cbf-11eb-8b47-d06737dce245.png">

## 先行PRをマージ後

<img width="400px" alt="スクリーンショット 2020-12-12 21 13 29 午後" src="https://user-images.githubusercontent.com/18912/101983590-66707c00-3cbf-11eb-8649-ac954179e47f.png">
<img width="400px" alt="スクリーンショット 2020-12-12 21 13 32 午後" src="https://user-images.githubusercontent.com/18912/101983591-67a1a900-3cbf-11eb-9325-b21131d55f4f.png">

### その場合のブランチの構造

<img width="619" alt="スクリーンショット 2020-12-12 21 24 45 午後" src="https://user-images.githubusercontent.com/18912/101983798-8d7b7d80-3cc0-11eb-8b7c-0e0d979a1cf0.png">


## (先行PRのブランチの削除を忘れて)後続ブランチをマージし後

<img width="400px" alt="スクリーンショット 2020-12-12 21 15 12 午後" src="https://user-images.githubusercontent.com/18912/101983595-6c665d00-3cbf-11eb-9cdc-71b469c9eb3c.png">
<img width="400px" alt="スクリーンショット 2020-12-12 21 15 14 午後" src="https://user-images.githubusercontent.com/18912/101983596-6f614d80-3cbf-11eb-8ab8-082861e25f84.png">

### その場合のブランチの構造

<img width="651" alt="スクリーンショット 2020-12-12 21 24 56 午後" src="https://user-images.githubusercontent.com/18912/101983799-8e141400-3cc0-11eb-98d4-bc1aa7d83334.png">

このような場合、マージされたブランチ (ここでは `features/capitalize_messages` ) から main へのPRを作りたいところだが、すでにこのブランチに対してPRは作られてるので、作ることはできません。ですので、

1. 更にブランチを派生させ、mainにマージさせるPRを作る
1. 手動でmainにマージしてしまう

後者はあまり濫用したくないので、前者で行うのが妥当な気がします。

