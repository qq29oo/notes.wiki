### ETH Mainnet
----
1. 下载Docker镜像：docker pull ethereum/client-go

2. 启动镜像：docker run -p 8545:8545 -it ethereum/client-go --cache=1024 --rpcapi=admin,eth,personal,txpool,net --syncmode=fast --rpc --rpcaddr=0.0.0.0 --rpccorsdomain=*（**主要是配置好docker的端口映射以及rpcapi即可**）

3. 检测ETH节点运行状况：geth attach http://localhost:8545

4. 执行eth.syncing / eth.blockNumber / admin.peers / admin.nodeInfo等命令查看节点运行状态即可

5. 若节点长时间无法寻找其他可以链接的节点，可以手动添加可靠的ETH节点，命令如下:admin.addPeer('enode://a979fb575495b8d6db44f750317d0f4622bf4c2aa3365d6af7c284339968eef29b69ad0dce72a4d8db5ebb4968de0e3bec910127f134779fbcb0cb6d3331163c@52.16.188.185:30303')(**enode的具体信息则需要自己寻找，在github等地方均有**)



### ETH Testnet
----
1. Ropsten 测试网直接调用主网的Docker镜像即可，只是启动参数添加--testnet即可: docker run -p 8545:8545 -it ethereum/client-go --testnet --cache=1024 --rpcapi=admin,eth,personal,txpool,net --syncmode=fast --rpc --rpcaddr=0.0.0.0 --rpccorsdomain=*

2. Rinkeby 测试网类似，命令: docker run -p 8545:8545 -it ethereum/client-go --rinkeby --cache=1024 --rpcapi=admin,eth,personal,txpool,net --syncmode=fast --rpc --rpcaddr=0.0.0.0 --rpccorsdomain=*

### ETH测试网资源
----
* Ropsten 水龙头:[https://faucet.ropsten.be/](https://faucet.ropsten.be/)
* Ropsten 浏览器:[https://ropsten.etherscan.io/](https://ropsten.etherscan.io/)
* Rinkeby 水龙头:[https://www.rinkeby.io/#faucet](https://www.rinkeby.io/#faucet)
* Rinkeby 浏览器:[https://www.rinkeby.io/#explorer](https://www.rinkeby.io/#explorer)
* Rinkeby水龙头使用方法:[http://suanbing.com/1552.html](http://suanbing.com/1552.html)
### BCH Testnet
----
1. Docker镜像: uphold/bitcoin-abc

2. 启动BCH测试网: docker run --env BITCOIN_ABC_DATA=/home/bitcoin/.bitcoin -p 8333:8333  -it uphold/bitcoin-abc \
-printtoconsole \
-testnet \
-rpcbind=0.0.0.0 \
-rpcport=8333 \
-rpcallowip=0.0.0.0/0 \
-rpcpassword=bch \
-rpcuser=bch 

**注意password和user的设置**

3. 检查BCH节点运行状况: curl --user bch --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "getblockcount", "params": [] }' -H 'content-type: text/plain;' http://127.0.0.1:8333/

4. BSV的搭建和BCH类似，Docker镜像地址: dymurray/bitcoin-sv-bitd

### BCH 测试网资源
----
* 水龙头:[https://coinfaucet.eu/en/bch-testnet/](https://coinfaucet.eu/en/bch-testnet/)
* 浏览器:[https://explorer.bitcoin.com/tbch](https://explorer.bitcoin.com/tbch)
* 在线钱包(方便测试):[https://ccoin.cash/#wallet](https://ccoin.cash/#wallet)
* 水龙头:[http://190.123.23.9:3002/](http://190.123.23.9:3002/)
* Testnet Peers:[http://testnet.imaginary.cash/peers](http://testnet.imaginary.cash/peers)
* 升级文档:[https://github.com/bitcoincashorg/bitcoincash.org/blob/master/workgroups/wg-testing/2019-05-15_upgrade_testnet.md](https://github.com/bitcoincashorg/bitcoincash.org/blob/master/workgroups/wg-testing/2019-05-15_upgrade_testnet.md)

### BCH 升级指南
------



### LTC Testnet
----
* Docker镜像:[https://github.com/uphold/docker-litecoin-core](https://github.com/uphold/docker-litecoin-core)
* 浏览器:[https://chain.so/testnet/ltc](https://chain.so/testnet/ltc)
* 水龙头:[https://faucet.xblau.com/](https://faucet.xblau.com/)
* TestTools:[http://testnet.litecointools.com/](http://testnet.litecointools.com/)
* 浏览器2:[https://tltc.bitaps.com/](https://tltc.bitaps.com/)

**部署Litecoin的命令和BCH类似，不作叙述**


### EOS Testnet
----
EOS由于其系统架构的复杂性，区块数量多，交易结构复杂等特性，导致其部署是一个较为复杂，坑也比较多，本人运用Docker也只能勉强运行起来测试网，且并没有完全完整的将测试网同步下来，因此也简单的在这记录一下节点部署的经历，本篇指的的Testnet是Jungle Testnet节点

从个人的一些经验和Github Issue的反馈来看，使用Docker来启动EOS节点会有较多的坑，eos官方也建议使用手动维护节点，可能核心的原因之一是eos节点在非正常退出的时候，无法正常处理内存中的区块信息，导致区块数据不完整，重启的时候就需要重新索引整条链的信息，而重头遍历需要较长的时间，对于普通服务器和团队开发也是种负担，因此可以直接调用第三方提供的[Api](https://eospark.com/openapi)，或者超级节点来获取eos的区块信息

Docker部署官方的资料:[https://github.com/EOSIO/eos/tree/master/Docker](https://github.com/EOSIO/eos/tree/master/Docker)


----
1. 下载eos官方镜像:docker pull eosio/eos
2. 启动镜像:

### EOS 一些开发资源
------
* p2p-address列表: [Mainnet](https://eosnodes.privex.io/?config=1)
* p2p-address列表: [Testnet](http://monitor.jungletestnet.io/#p2p)
* Jungle Testnet Monitor:[http://monitor.jungletestnet.io/#home](http://monitor.jungletestnet.io/#home)
* Mainnet Monitor:[https://bloks.io/](https://bloks.io/)
* 开发者文档:[https://developers.eos.io/eosio-nodeos/docs/overview-1](https://developers.eos.io/eosio-nodeos/docs/overview-1)
* Mainnet靠谱的History api:[https://public.eosinfra.io](https://public.eosinfra.io)
* Testnet History api:[http://junglehistory.cryptolions.io:18888](http://junglehistory.cryptolions.io:18888)


### XRP Testnet
----
* Testnet Json-Rpc:[https://s.altnet.rippletest.net:51234](https://s.altnet.rippletest.net:51234)
* Testnet 水龙头:[https://developers.ripple.com/xrp-test-net-faucet.html](https://developers.ripple.com/xrp-test-net-faucet.html)
* Testnet Explprer:[http://ripplerm.github.io/ripple-wallet/](http://ripplerm.github.io/ripple-wallet/)
* Testnet Data V2 Api:[https://testnet.data.api.ripple.com/v2/](https://testnet.data.api.ripple.com/v2/)**但该api获取的最新区块一直是旧的**
* Mainnet Json-Rpc:[https://s1.ripple.com:51234](https://s1.ripple.com:51234)

### 节点集群
----
有了这么多的代币的节点，作者所在的交易所则采用的是Kuberntes来进行所有的节点容器管理，为不同的节点分配特定的IP地址用于访问