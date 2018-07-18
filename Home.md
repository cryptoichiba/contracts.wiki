ウェブ側の情報は[ichibaプロジェクト側のWiki](https://github.com/cryptoichiba/ichiba/wiki)を参照のこと

* 開発環境構築
    1. gethをインストールする
    1. gethの基本ユーザー設定を生成させる
        * `geth`を一度実行し、exit
    1. プライベートチェーンの設定を準備
        * `/Users/ユーザー名/Library/Ethereum/`が出来ていることを確認し、そのディレクトリで`mkdir private`する
        * 以下の内容の`genesis.json`を`/Users/ユーザー名/Library/Ethereum/private`に設置する
            > {
  "config": {
    "chainId": 123,
    "homesteadBlock": 0,
    "eip155Block": 0,
    "eip158Block": 0
  },
  "alloc": {
      "0xe10aca52ba1f10dd85272af7b3ca1b1d753c1d57": {
      "balance": "1000000000000000000000000"
    }
  },
  "coinbase": "0x0000000000000000000000000000000000000000",
  "difficulty": "0x20000",
  "extraData": "",
  "gasLimit": "0x7a1200",
  "nonce": "0x0000000000000042",
  "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "timestamp": "0x00"
}
    1. gethのプライベートチェーン初期化
        * `cd /Users/ユーザー名/Library/Ethereum/private`
        * `geth init --datadir . genesis.json`
        * `geth --datadir . --networkid 123 --maxpeers 10 console --rpc --rpcaddr localhost --rpcport 8545 --rpccorsdomain "*" --port 30304`
    1. アカウント作成
        * gethのコンソールが出てくるので
            * `personal.importRawKey("20b46f987f0b65aa19654b7361edc2c8716c70c2fe0f9592f000dafc2ca9f91f","_任意のPassword_")`
            * `miner.setEtherbase("0xe10aca52ba1f10dd85272af7b3ca1b1d753c1d57")`
            * `exit`
        * `vim password-file`で新規ファイルを作成し、上記で設定したパスワードを平文で書いて保存
    1. プライベートチェーン起動&マイニング開始
        * `geth --datadir . --networkid 123 --maxpeers 10 console --mine --rpc --unlock 0 --password password-file --rpcaddr localhost --rpcport 8545 --rpccorsdomain "*" --port 30304`

* Deploy手順
    * (入ってなければ)npmをインストール
    * truffleをインストールする
    * `contracts/solidity`ディレクトリ配下で`truffle test --network private`を実行
    * それでdeployされたコントラクトのアドレスがもしapplication.ymlに記述されたものと違ってしまってたらgethを一旦とめて、
        1. `rm -rf geth && geth init --datadir . genesis.json` (ブロックチェーンのリセット)
        1. `truffle test --network private`

* メモ
    * gethの起動時に --port 30304を指定しているのは、デフォルトのポート30303がインストールしたgethのサービスとかで掴まれていることが多いため。前のプロセスが残っていて30304も使えない場合は30305とかにして起動してしまってよい。OSを再起動すればリセットされる。