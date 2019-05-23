### USDC 部署教程
-----
**找到USDC基础合约（token.sol）和代理合约(proxy.sol)**

基础合约: [FiatTokenV1.sol](https://etherscan.io/address/0x0882477e7895bdc5cea7cb1552ed914ab157fe56#code)

代理合约: [FiatTokenProxy.sol](https://etherscan.io/address/0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48#code)

------
**部署基础合约到Ropsten测试网中**

将两本合约直接打开放到Remix中，先编译基础合约（token.sol），然后Deploy到测试网，记录好[基础合约地址](https://ropsten.etherscan.io/address/0xbd134fe29f3e35fc4c1ff00ba43e8d372bfd63e9)

![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_1.png)

------
**部署代理合约到Ropsten测试网中**

继续编译代理合约(proxy.sol)，deploy到测试网中，部署的合约选择AdminUpgradeabilityProxy ， 同时参数写入上面的基础合约的合约地址，点击Deploy

发布后也保存好[代理合约的地址](https://ropsten.etherscan.io/address/0x2ddbd8133aec4fb30d850cf36258af3369919f5f)

![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_2.png)

------
**初始化代理合约的管理员地址**

Remix中打开代理合约，调用代理合约的changeAdmin方法，参数填一个自己能控制的账户地址
![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_3.png)

------
**将基础合约加载代理合约**

Remix中打开基础合约，在Run界面，选择At address，加载上面创建的代理合约的地址
![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_4.png)

------
**加载了代理合约后的，Remix右下共有三个合约**
![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_5.png)

------
**将基础合约进行初始化**

Remix中打开第三个合约，调用该合约的initialize方法，参数可以参照USDC的参数填写，然后发起交易

注意USDC的小数点是6位

![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_6.png)

------
**配置允许增发代币的地址和数量**

在该合约下，选择configureMinter方法，在minter参数填入允许增发代币的地址，minterAllowedAmount:填入增发数量

![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_7.png)

-----
**增发代币**

在该合约下，选择mint方法，填入上面允许增发的地址以及数量，发送交易后，即可看到自己的地址下增加了USDC币
![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_8.png)

![](https://raw.githubusercontent.com/wiki/qq29oo/cryptocurrency/deploy_9.png)
------
**代币转账**

代币增发到足够后，则可以在自己的地址往其他地址转移USDC币了，后面即可模拟充值和提现USDC

-----

**本文测试地址**

合约基础地址0xbd134fe29f3e35fc4c1ff00ba43e8d372bfd63e9

合约代理地址0x2ddbd8133aEC4Fb30d850cf36258Af3369919F5F

metamask中导入代理地址才可以看到USD coin

------
PAX和其他的稳定币部署方法均类似，主要得结合源码以及官方的测试用例去进行部署
