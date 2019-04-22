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

### BCH Testnet
----

