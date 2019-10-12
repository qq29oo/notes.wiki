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
步骤思路:
1. 对传入的地址，进行base58 check decode 处理，得到16进制字符串（hex string） 或者 bytes 数组
2. 对hex string 进行分割，把前两位的prefix 进行替换，拼接到后面的payload，得到新的hex string_2
3. 对新的hex string_2进行两次hash
4. 得到的hash值，去前面4个字节，得到checksum校验码
5. 将checksum 校验码拼接在 hex string_2 后面
6. 把5.的字符串，调用base58 check encode编码，即为替换了前缀后的P2SH地址。
7. 主要是对bitcoin的p2sh地址生成进行了参考而实现
------
参考代码如下: 


    //下面的工具类主要是传入一个地址，把相反的p2sh算出来
    public static String addressConvert(String address) {


        byte[] base58Bytes = Base58.decodeChecked(address);
        String hex = Stringification.asciiToHex(base58Bytes);

        //get prefix
        String prefix = hex.substring(0, 2);

        //get payload
        String payload = hex.substring(2);

        //change prefix
        String newPrefix = "";
        switch (prefix){
            case "3a": // 0x3a : testnet p2sh new Q-address
                newPrefix = "c4";
                break;
            case "c4": // 0xc4 : testnet p2sh deprecated 2-address
                newPrefix = "3a";
                break;
            case "32": // 0x32 : mainnet p2sh new M-address
                newPrefix = "05";
                break;
            case "05": // 0x05 : mainnet p2sh deprecated 2-address
                newPrefix = "32";
                break;
            default: // normal address return
                return address;
        }

        //add new prefix + payload
        String newPrefixAndPayload = newPrefix + payload;

        //double hash newPrefixAndPayload
        byte[] doubleHashBytes = Sha256Hash.hashTwice(Stringification.hexToByte(newPrefixAndPayload));

        //change hash bytes to hex str
        String doubleHashHexStr = Stringification.asciiToHex(doubleHashBytes);

        //get checksum
        String checkSum = doubleHashHexStr.substring(0,8);

        //new prefix + payload + checkSum
        String result = newPrefixAndPayload + checkSum;
        String newAddress = Base58.encode(Stringification.hexToByte(result));

        return newAddress;

    }





------------------
**※ 参考文献** :
 
[https://blog.trezor.io/litecoins-new-p2sh-segwit-addresses-843633e3e707](https://blog.trezor.io/litecoins-new-p2sh-segwit-addresses-843633e3e707)

[https://litecoin-project.github.io/p2sh-convert/](https://litecoin-project.github.io/p2sh-convert/)

[https://bitcoin.stackexchange.com/questions/84428/convert-m-address-to-3-address-ltc](https://bitcoin.stackexchange.com/questions/84428/convert-m-address-to-3-address-ltc)

[https://litecoin-club.info/convert-litecoin-address-to-legacy/](https://litecoin-club.info/convert-litecoin-address-to-legacy/)

[https://bitcoin.stackexchange.com/questions/62781/litecoin-constants-and-prefixes](https://bitcoin.stackexchange.com/questions/62781/litecoin-constants-and-prefixes)

[https://bitcoin.stackexchange.com/questions/85760/p2sh-to-ltc-address-with-m?rq=1](https://bitcoin.stackexchange.com/questions/85760/p2sh-to-ltc-address-with-m?rq=1)
