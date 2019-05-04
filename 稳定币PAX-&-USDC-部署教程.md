### USDC 部署教程
-----
**找到USDC基础合约（token.sol）和代理合约(proxy.sol)**

基础合约: [FiatTokenV1.sol](https://etherscan.io/address/0x0882477e7895bdc5cea7cb1552ed914ab157fe56#code)

代理合约: [FiatTokenProxy.sol](https://etherscan.io/address/0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48#code)

------
**部署基础合约到Ropsten测试网中**

将两本合约直接打开放到Remix中，先编译基础合约（token.sol），然后Deploy到测试网，记录好[基础合约地址](https://ropsten.etherscan.io/address/0xbd134fe29f3e35fc4c1ff00ba43e8d372bfd63e9)
[pic1]

------
**部署代理合约到Ropsten测试网中**

继续编译代理合约(proxy.sol)，deploy到测试网中，部署的合约选择AdminUpgradeabilityProxy ， 同时参数写入上面的基础合约的合约地址，点击Deploy

发布后也保存好[代理合约的地址](https://ropsten.etherscan.io/address/0x2ddbd8133aec4fb30d850cf36258af3369919f5f)