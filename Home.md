

区块链浏览器接口api说明:

区块链浏览器中有如下接口用的是sse（Server-Sent Events ,服务端可以将事件推送给客户端）
1）获取当前状态
2）获取当前区块链
3）当前所有的钱包
4）当前besthash
5）当前p2p peer信息

返回的结构都是json结构，这几个接口里面都有个type字段分别对应为1,2,3,4,5， 对应的请求地址都为 http://36.158.255.9:8080/v1/sse
data字段里面是返回的具体数据

获取当前状态接口里面，各字段的含义
{
    "data": {
        "BestHeight": 7, //当前区块链的高度
        "TotalCoin": 450,  //当前总共有多少个币
        "BestHash": "000000294471bdff87c9f5322ebdfa532d7db3f4204a4eae501b4709feb7e098", //当前区块的hash
        "TargetBits": 25//当前难度位数
    }, 
    "type": 1  //sse 接口类型，1为获取当前状态接口
}

获取当前区块链接口里面，各个字段的含义
{
    "data": [
        {
            "Head": {                       //每个区块头里面包含的信息
                "Version": 0,             //版本
                 "Hash": 00000008774201d62bfbab8186bb3a3fd0962d18ff6ef2e5f541e1d6f73e5908, //该块的hash 
                "PrevHash": "00000008774201d62bfbab8186bb3a3fd0962d18ff6ef2e5f541e1d6f73e5908",  //前面区块的hash
                "MerkleHash": "0000000000000000000000000000000000000000000000000000000000000000", // Merkle Hash
                "Timestamp": 1625455252, //生成区块的时间戳
                "TargetBits": 26,                  //生成区块时的难度位数
                "Nonce": 38722659            //生成区块时的随机数
            }, 
            "Traditions": [                    //每个区块里面包含的交易信息
                {
                    "Id": "0f7c318f257c3854b6fe37b18dfbcedaf8be31569e38d97fa726aef96815c658",  //交易id
                    "Txs": [      //每个交易里面包含的transaction
                        {
                            "Id": "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000070000",  //transaction id
                            "Vins": [   // 每个transaction里面包含的输入信息
                                {
                                    "Tdid": "",                  // 每个输入信息的交易id tdid
                                    "Txid": "",                 // 每个输入信息的交易transaction id txid
                                    "H": -1,                    //每个输入关联的输出所在交易的index
                                    "V": 0,                       //每个输入关联的输出所在交易的输出index
                                    "SignatureScript": "00",  //签名脚本
                                    "PubKey": ""         //公钥
                                }
                            ], 
                            "Vouts": [               // 每个transaction里面包含的输出信息
                                {
                                    "Amount": 50,  // 输出金额
                                    "PkScript": "12984LawZL6STCqmixWBNzAT6YAUk26qep" //输出脚本
                                }
                            ], 
                            "CoinName": "mtc"  //币名
                        }
                    ], 
                    "Type": 83   //交易的类型 0 为单个交易 1 为多个交易 2 为注册新币交易 此处83值可能有问题
                }
            ], 
            "Size": 523 //所有交易的总大小单位为字节
        }
        // ... 
    ], 
    "type": 2 //sse 接口类型，2为获取当前区块链接口
}

获取当前所有钱包地址，各个字段的含义，钱包地址数组列表，type 为sse 接口类型，3为获取当前所有的钱包接口
["12984LawZL6STCqmixWBNzAT6YAUk26qep"],"type":3}

获取当前besthash， 各个字段的含义，当前块的hash，type 为sse 接口类型，4为获取当前besthash接口
{"data":"000000294471bdff87c9f5322ebdfa532d7db3f4204a4eae501b4709feb7e098","type":4}

当前p2p peer信息，各个字段的含义，获取p2p peer的信息，data里面为peer的ip地址数组，type 为sse 接口类型，5为获取当前p2p peer接口
{"data":[],"type":5}


******************************************************
剩余的接口为非sse接口，是普通的http接口，如果后端有错误信息时会和data平级多个msg字段，里面为错误说明，不报错时没有该字段

获取某个区块接口 http://36.158.255.9:8080/v1/getblock?hash="xxxx"
请求参数需要有hash字段代表某个区块的hash
返回结果如下，各字段含义和前面获取整个区块接口里面字段一样
{
    "data": {
        "Head": {
            "Version": 0, 
             "Hash": 00000008774201d62bfbab8186bb3a3fd0962d18ff6ef2e5f541e1d6f73e5908,
            "PrevHash": "0000001dcf2c8fcacae266f302573ed2bdfa15fb90cdc966fbb593dbc7af065c", 
            "MerkleHash": "0000000000000000000000000000000000000000000000000000000000000000", 
            "Timestamp": 1625455228, 
            "TargetBits": 27, 
            "Nonce": 200833731
        }, 
        "Traditions": [
            {
                "Id": "1361b53f3c691bb312e0fa241e1a7bfdfa9dc7d0cc9c81e8c7c6ae56cdf51b1e", 
                "Txs": [
                    {
                        "Id": "df764e4c5f99b7e4a5e443cd77940096cea96a6f48a4dcc0ef1e5188ff78d83a00000000000000060000", 
                        "Vins": [
                            {
                                "Tdid": "", 
                                "Txid": "", 
                                "H": -1, 
                                "V": 0, 
                                "SignatureScript": "00", 
                                "PubKey": ""
                            }
                        ], 
                        "Vouts": [
                            {
                                "Amount": 50, 
                                "PkScript": "18MhrorCPJ876XDqxr51wBmWmXNgTmczk2"
                            }
                        ], 
                        "CoinName": "mtc"
                    }
                ], 
                "Type": 83
            }
        ], 
        "Size": 523
    }
}


获取索引接口 http://36.158.255.9:8080/v1/getindex?hash="xxxx"根据提供的hash字段获取索引信息
{
    "data": {
        "Prev": "00000008774201d62bfbab8186bb3a3fd0962d18ff6ef2e5f541e1d6f73e5908", //前面块的hash
        "Height": 7,  块的高度
        "Ntd": 1  //当前块包含多少个交易
    }
}


获取transaction接口 http://36.158.255.9:8080/v1/gettransaction?txid="xxxx" 根据提供的txid字段 ，返回的结果的字段说明和前面的整个区块字段一样
{
    "data": {
        "Id": "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000070000", 
        "Vins": [
            {
                "Tdid": "", 
                "Txid": "", 
                "H": -1, 
                "V": 0, 
                "SignatureScript": "00", 
                "PubKey": ""
            }
        ], 
        "Vouts": [
            {
                "Amount": 50, 
                "PkScript": "12984LawZL6STCqmixWBNzAT6YAUk26qep"
            }
        ], 
        "CoinName": "mtc"
    }
}


http://36.158.255.9:8080/v1/gettransactionbytradition?tdid="xxxx"&txid="xxx" 
根据   tradition tdid和transaction txid获取transaction，返回的结果的字段说明和前面的整个区块字段一样
{
    "data": {
        "Id": "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000070000", 
        "Vins": [
            {
                "Tdid": "", 
                "Txid": "", 
                "H": -1, 
                "V": 0, 
                "SignatureScript": "00", 
                "PubKey": ""
            }
        ], 
        "Vouts": [
            {
                "Amount": 50, 
                "PkScript": "12984LawZL6STCqmixWBNzAT6YAUk26qep"
            }
        ], 
        "CoinName": "mtc"
    }
}

http://36.158.255.9:8080/v1/gettradition?tdid="xxx"
根据tdid获取交易，返回的结果的字段说明和前面的整个区块字段一样
{
    "data": {
        "Id": "0f7c318f257c3854b6fe37b18dfbcedaf8be31569e38d97fa726aef96815c658", 
        "Txs": [
            {
                "Id": "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000070000", 
                "Vins": [
                    {
                        "Tdid": "", 
                        "Txid": "", 
                        "H": -1, 
                        "V": 0, 
                        "SignatureScript": "00", 
                        "PubKey": ""
                    }
                ], 
                "Vouts": [
                    {
                        "Amount": 50, 
                        "PkScript": "12984LawZL6STCqmixWBNzAT6YAUk26qep"
                    }
                ], 
                "CoinName": "mtc"
            }
        ], 
        "Type": 83
    }
}

http://36.158.255.9:8080/v1/getnewaddress
获取新的钱包地址，返回一个钱包地址
{"data":"1N1K9UoyBUoVzETchXZgLJR7sTVVkZkfUD"}


http://36.158.255.9:8080/v1/getunspent?address="xxx"
根据钱包地址获取unspent ，需要传address字段做为钱包地址，返回结果为utxo的key和金额
{
    "data": {
        "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000020000ffffffff00000000": 50, 
        "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000030000ffffffff00000000": 50, 
        "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000040000ffffffff00000000": 50, 
        "75657eeb9ce3d9aed60c6256b6f4a37c4f843bbccb385eaa58515e84478ef2ae00000000000000070000ffffffff00000000": 50, 
        "e10b28ab2780c2dc396ccad677df2bb7c992116b7794f60db99f65366e8844ac00000000000000050000ffffffff00000000": 52
    }
}