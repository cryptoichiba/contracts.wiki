ウェブ側の情報は[ichibaプロジェクト側のWiki](https://github.com/cryptoichiba/ichiba/wiki)を参照のこと

* [コンポーネント図](https://docs.google.com/presentation/d/1BX8a3IO0CWtIJ-AFQF2K87rnDBUObxstCIn11HCFgeg/edit#slide=id.p1)
* [プライベートチェーンの構築方法](https://github.com/cryptoichiba/contracts/wiki/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88%E3%83%81%E3%82%A7%E3%83%BC%E3%83%B3%E3%81%AE%E6%A7%8B%E7%AF%89%E6%96%B9%E6%B3%95)
* 概要
    * レポジトリはbancorのフォーク(0.3.17時点)をベースにしている
    * migrations、testの中身はすべて自前のものに差し替え
    * solidity/contract 配下の、以下2フォルダの内容を除きBancorのソースを利用
        * solidity/contract/Financie は独自のソースコード
        * solidity/contract/DucthAuction はRaidenのトークンセールのソースコード(小規模なのと、ERC20はBancorの実装を利用したためforkしていない)
    * ローカルの開発、staging、betaはいずれも同一のgeth private networkを利用している
    * それぞれで異なるウォレット/そこからデプロイされたコントラクトを利用することで、お互い干渉しないようにする
    * 利用するウォレットは以下の通り
        * A：コントラクトデプロイ用のオーナーウォレット
        * B：取引所の手数料などを受け取るチーム用ウォレット
        * C：個人ユーザーウォレット

|環境|ローカル|Staging|Beta|
|---|---|---|---|
|A|各自作成|0xe10Aca52ba1F10dD85272Af7b3ca1b1D753C1d57|0xa63789eaa34638c677D4AdD8A848e445D6a4b5a9|
|B|各自作成|0x93d6007D62B24C30cFF187A2185865c9aCcaC8A4|0xD9745E4F50E52A6aF4E7108fD16d47602A9e57e3|
|C|各自作成|←と同じものをつかってもよい|←と同じものをつかってもよい|

* 開発環境構築
    1. gethをインストールする
    1. (入ってなければ)npmをインストール
    1. truffleをインストールする
    1. MetaMaskで以下のウォレットを作成する
        * A:deploy用のマスターウォレット
        * B:チーム報酬受取確認用のウォレット
        * C:個人ユーザー/ヒーローのUX検証用のウォレット
    1. Aのプライベートキーをエクスポートする
    1. envに対して上記Aのプライベートキーを設定(.bash_profileに書いておくとよい)
        * export ETH_WORKER_KEY={Aのプライベートキー}
            * ※ アドレスではなくprivate keyを設定すること！
    1. Aのアカウントにdeploy用のガス用にETH残高を取得する
        1. MetaMaskでAのアカウントを選択し、残高が0ETHであることを確認する
        1. https://staging-web.financie.io/setting/address#request-ether-section でETHをリクエストするボタンを押す
            * ※ETHをもらうために利用するだけなので、下の「利用中のウォレット」などの表示は気にしなくてよい
        1. 付与されたメッセージが表示されたあと、MetaMaskで残高が1000ETHになったことを確認する

* Deploy手順
    * `contracts/solidity`ディレクトリ配下で`truffle test --network private`を実行
    * 出力されるコントラクトのアドレスをRailsAdminから設定
        * /admin/system_contract_address を開く
        * **新規レコードとして**追加
        * チームウォレットのアドレスにはBの**アドレス**を設定する
            * ※ private keyではなくアドレスを設定すること！

* 動作確認
    * truffleによるdeploy結果の確認
        * MetaMaskをCのウォレットに切り替える
        * http://localhost:3456/setting/address#request-ether-section で「登録」をおす
        * 登録成功したメッセージが出たら「反映」を押す(この時点でdeployの仕組みはうまくいっていることを確認できたことになる)
    * ワーカーの確認
        * [ichibaプロジェクト側のWiki](https://github.com/cryptoichiba/ichiba/wiki)を参考に、RedisとSidekiqを起動する
        * 管理画面 http://localhost:3456/maintenance/ を表示する
        * カードを発行する
        * Sidekiqのプロセスを確認し、正常に発行出来たログがでていれば成功