# 逆引きコマンド集

|目的|方法|
|---|---|
|clone|`git clone --recurse-submodules git@github.com:Desert-sabaku/suzukaze.git`|
|submoduleだけ追加clone|`git submodule update --init --recursive`|
|親のsubmodule参照を更新|`shared`内でfetchし，親でmerge．もしくは単に`git submodule update --remote`|
|`shared`を編集|普通に`shared`をいじる|
|`shared`にコミット|普通に`git commit`|
|`shared`の差分|`git diff --cached --submodule`|
|子のpushを忘れている場合，親のsubmoudule更新を止める|`git push --recurse-submodules=check`|
|そもそも一緒にpushしてくれる|`git push --recurse-submodules=on-demand`|

# どういう運用か

このプロジェクトでは機密ファイルをこのすずかぜメインリポジトリから参照する用途で使います．適当なクラウドストレージに挙げてもいいんですが，リポジトリの構造上，適切なパスにに動画等があることを強く要求する場合があり，この管理の面倒さ等を踏まえてsubmoduleを使う判断です．

# 使い方

1. 初めての方は両リポジトリの招待を受けてください．
2. submoduleごとローカルに落としてください．
3. `gesture-detection/shared`としてsubmoduleが落ちます．参照先はprivateなのでコラボレーターでないと拒否られます．

参照等を適切に管理しないと壊れるので注意してください．