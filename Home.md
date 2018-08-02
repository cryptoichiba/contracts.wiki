ウェブ側の情報は[ichibaプロジェクト側のWiki](https://github.com/cryptoichiba/ichiba/wiki)を参照のこと
[プライベートチェーンの構築方法](https://github.com/cryptoichiba/contracts/wiki/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%99%E3%83%BC%E3%83%88%E3%83%81%E3%82%A7%E3%83%BC%E3%83%B3%E3%81%AE%E6%A7%8B%E7%AF%89%E6%96%B9%E6%B3%95)

* 概要
    * ローカルの開発、staging、betaはいずれも同一のgeth private networkを利用している
    * それぞれで異なるウォレット/そこからデプロイされたコントラクトを利用することで、お互い干渉しないようにする

* 開発環境構築
    1. gethをインストールする
    1. (入ってなければ)npmをインストール
    1. truffleをインストールする
    1. MetaMaskで以下のウォレットを作成し、プライベートキーをエクスポートする
        * A:deploy用のマスターウォレット
        * B:チーム報酬受取確認用のウォレット
    1. envに対して上記プライベートキーを設定(.bash_profileに書いておくとよい)
        * export ETH_WORKER_KEY={Aのプライベートキー}

* Deploy手順
    * `contracts/solidity`ディレクトリ配下で`truffle test --network private`を実行
    * 出力されるコントラクトのアドレスをRailsAdminから設定
        * /admin/system_contract_address を開く
        * **新規レコードとして**追加
        * チームウォレットのアドレスにはBのアドレスを設定する
