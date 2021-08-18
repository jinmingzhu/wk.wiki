<center>区块链浏览器接口api说明:</center>

区块链浏览器中有如下接口用的是sse（Server-Sent Events ,服务端可以将事件推送给客户端）<br/>
1）获取当前状态<br/>
2）获取当前区块链<br/>
3）当前所有的钱包<br/>
4）当前besthash<br/>
5）当前p2p peer信息<br/>

返回的结构都是json结构，这几个接口里面都有个type字段分别对应为1,2,3,4,5，对应的请求地址都为 http://ip:8080/v1/sse （ip对应指定节点地址下同）
data字段里面是返回的具体数据

* 获取当前状态接口里面，返回结果各字段含义
```code
{
    "data": {
        "BestHeight": 1, //当前区块链的高度
        "TotalCoin": "100.00000000", //当前总币
        "BestHash": "00000075a8aa66cad819b0b0ca77707b23745fee9ed3aca3d80ebbad7c20ef7e",//当前区块hash
        "BestTargetBits": 25,//当前难度位
        "TargetBits": 26,//下一个块难度位
        "AverageMiningDuration": 22,//平均挖矿时间
        "CoinsMap": {//coin 信息
            "0000": {
                "Name": "mtc" //coin 名字
            }
        }
    },
    "type": 1 //sse 接口类型，1为获取当前状态接口
}
```

* 获取当前区块链接口里面，返回结果各字段含义
```code
{
    "data": [{
        "Head": {
            "Version": 0, //版本
            "Hash": "00000075a8aa66cad819b0b0ca77707b23745fee9ed3aca3d80ebbad7c20ef7e", //块hash
            "PrevHash": "00000069096f1adfd45396c00074f6362c6ffa5f545118a24985fe365da7425a", //前面块hash
            "MerkleHash": "0000000000000000000000000000000000000000000000000000000000000000", //Merkle Hash
            "StartTimestamp": 1629274885, //开始时间
            "EndTimestamp": 1629274925,  //结束时间
            "TargetBits": 25, //难度位
            "Nonce": 48575152 //随机数
        },
        "Traditions": [{
            "Id": "163235664f3eaec5d7a9446208797d86548653135283e0ae11c4483df79031c0", //交易id
            "Txs": [{
                "Id": "a450ad5c8b5829b317a4b51379a49add10446754c837b79ccb0ad80d7d69fc4e00000000000000010000" //tx id
            }],
            "Type": 0 //交易的类型 0 为单个交易 1 为多个交易 2 为注册新币交易
        }, ...],
        "Weight": 4, //块weight
        "Height": 1, //块高度
        "Ntd": 2 //块交易数
    }, ...],
    "type": 2 //sse 接口类型，1为获取当前状，2为获取当前区块链接口
}
```

* 获取当前所有钱包地址，返回结果各字段含义
```code
{
    "data": ["MT13AebtBVdthZ6vhv8Ga57gdF2k2PKVwVgM", ...], // 钱包地址数组
    "type": 3 //sse 接口类型，3为获取当前所有的钱包接口
}
```

* 获取当前besthash，返回结果各字段含义
```code
{
    "data": "00000075a8aa66cad819b0b0ca77707b23745fee9ed3aca3d80ebbad7c20ef7e", //块hash
    "type": 4 //sse 接口类型，4为获取当前besthash接口
}
```

***********************************************************
剩余的接口为非sse接口，是普通的http接口，如果后端有错误信息时会和data平级多个msg字段，里面为错误说明，不报错时没有该字段

* http://ip:8080/v1/getblock?hash="xxxx"
获取某个区块接口 
请求参数需要有hash字段代表某个区块的hash
返回结果各字段含义
```code
{
    "data": {
        "Head": {
            "Version": 0, //版本
            "Hash": "00000075a8aa66cad819b0b0ca77707b23745fee9ed3aca3d80ebbad7c20ef7e", //块hash
            "PrevHash": "00000069096f1adfd45396c00074f6362c6ffa5f545118a24985fe365da7425a", //前面块hash
            "MerkleHash": "0000000000000000000000000000000000000000000000000000000000000000", //Merkle Hash
            "StartTimestamp": 1629274885, //开始时间
            "EndTimestamp": 1629274925,  //结束时间
            "TargetBits": 25, //难度位
            "Nonce": 48575152 //随机数
        },
        "Traditions": [{
            "Id": "163235664f3eaec5d7a9446208797d86548653135283e0ae11c4483df79031c0", //交易id
            "Txs": [{
                "Id": "a450ad5c8b5829b317a4b51379a49add10446754c837b79ccb0ad80d7d69fc4e00000000000000010000" //tx id
            }],
            "Type": 0 //交易的类型 0 为单个交易 1 为多个交易 2 为注册新币交易
        }, ...],
        "Weight": 4, //块weight
        "Height": 1, //块高度
        "Ntd": 2 //块交易数
    }
}
```

* http://ip:8080/v1/getindex?hash="xxxx"
获取索引接口 根据提供的hash字段获取索引信息
返回结果各字段含义
```code
{
    "data": {
        "Prev": "00000008774201d62bfbab8186bb3a3fd0962d18ff6ef2e5f541e1d6f73e5908", //前面块hash
        "Height": 7,  块高度
        "Ntd": 1  //块包含多少个交易
    }
}
```

* http://ip:8080/v1/gettransaction?txid="xxxx"
获取transaction接口  根据提供的txid字段 ，返回结果各字段含义
```code
{
    "data": {
        "Id": "a450ad5c8b5829b317a4b51379a49add10446754c837b79ccb0ad80d7d69fc4e00000000000000010000", //transaction id
        "Vins": [{
            "Tdid": "", //refer tradition id
            "Txid": "", //refer transaction id
            "H": -1, // refer tradition index
            "V": -1, // refer output index
            "SignatureScript": "00", // 签名
            "PubKey": "" // 公钥
        }],
        "Vouts": [{
            "Amount": "60.00000000", //输出值
            "PkScript": "MT1E5ZKZnKqfvvNc1MGvrfgHfNL73kJf7Tji" //输出脚本
        }],
        "CoinId": {
            "Name": "mtc" //coin的名字
        }
    }
}
```

* http://ip:8080/v1/gettransactionbytradition?tdid="xxxx"&txid="xxx" 
根据tradition tdid和transaction txid获取transaction，返回结果各字段含义
```code
{
    "data": {
        "Id": "a450ad5c8b5829b317a4b51379a49add10446754c837b79ccb0ad80d7d69fc4e00000000000000010000", //transaction id
        "Vins": [{
            "Tdid": "", //refer tradition id
            "Txid": "", //refer transaction id
            "H": -1, // refer tradition index
            "V": -1, // refer output index
            "SignatureScript": "00", // 签名
            "PubKey": "" // 公钥
        }],
        "Vouts": [{
            "Amount": "60.00000000", //输出值
            "PkScript": "MT1E5ZKZnKqfvvNc1MGvrfgHfNL73kJf7Tji" //输出脚本
        }],
        "CoinId": {
            "Name": "mtc" //coin的名字
        }
    }
}
```

* http://ip:8080/v1/gettradition?tdid="xxx"
根据tdid获取交易，返回结果各字段含义
```code
{
    "data": {
        "Id": "163235664f3eaec5d7a9446208797d86548653135283e0ae11c4483df79031c0", //tradition id
        "Txs": [{ //以下信息字段说明和获取transaction接口一样
            "Id": "a450ad5c8b5829b317a4b51379a49add10446754c837b79ccb0ad80d7d69fc4e00000000000000010000",
            "Vins": [{
                "Tdid": "",
                "Txid": "",
                "H": -1,
                "V": -1,
                "SignatureScript": "00",
                "PubKey": ""
            }],
            "Vouts": [{
                "Amount": "60.00000000",
                "PkScript": "MT1E5ZKZnKqfvvNc1MGvrfgHfNL73kJf7Tji"
            }],
            "CoinId": {
                "Name": "mtc"
            }
        }],
        "Type": 0,
        "Confirm": 0
    }
}
```

* http://ip:8080/v1/getunspent?address="xxx"
根据钱包地址获取unspent，address字段为空获取所有address信息
一个钱包有多个地址，每个地址下有多个utxo
```code
{
    "data": {
        "Total": {
            "mtc": "100.00000000" //该钱包所有地址下总的mtc值
        },
        "Addresses": {
            "MT12984LawZL6STCqmixWBNzAT6YAUk26qep": {
                "Total": {
                    "mtc": "40.00000000" //该地址下总的mtc值
                },
                "Utxos": [{
                    "Key": "50380d04b87763522b3ed6635f50f156494b93b855956397c116e86a717ef472000000000000000100000000000100000000", //该地址下每个utxo的key
                    "Amount": "40.00000000", //amount值
                    "Height": 1, //该utxo所在块高度
                    "Confirm": 1 //该utxo所在块被确认
                },...]
            },...]
            }
        }
    }
}
```