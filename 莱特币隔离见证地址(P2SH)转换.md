### 问题背景
-------
使用莱特币的节点进行地址相关的操作的时候（如生成地址，查询地址余额等），节点接收和使用的都是新版的隔离见证地址(P2SH)

而用户进行充币 / 提币等的一些操作的时候，给我们的地址经常会有老的地址，因此需要对两种的地址进行转换处理

**P2SH格式如下**:

* Mainnet:

 新版地址格式 : MNoxCuLwhTcJznkrJAQm9XAsdj6HhJbn6G

 老版地址格式 : 3Gbou1vykLktCHUxCHRRKsvUK2VqmnTHtP

* Testnet:

 新版地址格式 : QLitf62VyLitAkzp7ferifVj6Wyv9e7sE9

 老版地址格式 : 2MsN8Y5AFxEfo2aEmVZcqdy4Hx8Y6DoxRGg





### 解决办法
-------





**※ 参考文献** :
 
[https://blog.trezor.io/litecoins-new-p2sh-segwit-addresses-843633e3e707](https://blog.trezor.io/litecoins-new-p2sh-segwit-addresses-843633e3e707)

[https://litecoin-project.github.io/p2sh-convert/](https://litecoin-project.github.io/p2sh-convert/)

[https://bitcoin.stackexchange.com/questions/84428/convert-m-address-to-3-address-ltc](https://bitcoin.stackexchange.com/questions/84428/convert-m-address-to-3-address-ltc)

[https://litecoin-club.info/convert-litecoin-address-to-legacy/](https://litecoin-club.info/convert-litecoin-address-to-legacy/)

[https://bitcoin.stackexchange.com/questions/62781/litecoin-constants-and-prefixes](https://bitcoin.stackexchange.com/questions/62781/litecoin-constants-and-prefixes)

[https://bitcoin.stackexchange.com/questions/85760/p2sh-to-ltc-address-with-m?rq=1](https://bitcoin.stackexchange.com/questions/85760/p2sh-to-ltc-address-with-m?rq=1)
