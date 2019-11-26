### 0. How to get free Token for wechaty-puppet-padplus?

The more info at [here](https://github.com/wechaty/wechaty/wiki/Support-Developers), we can apply it by email for free.

### 1. What the differents between wechaty-puppet-padpro and wechaty-puppet-padplus?

We have a brief summary of it, the link -> [Puppet Comparison](https://github.com/botorange/wechaty-puppet-padplus/blob/master/readme.md).


> *Welcome contribute to add more FAQ infos for the developers.*
### 2. When the terminal starts the project, the QR code is deformed
![](https://upload-1258770845.cos.ap-chengdu.myqcloud.com/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20191125103703.jpg)
```js
//modify the small:true to small:false
bot.on('scan', (qrcode) => {
    generate(qrcode, {
      small: true
    })
```

***
```js
//changed
bot.on('scan', (qrcode) => {
    generate(qrcode, {
      small: false
    })
```
### 3.Problems about copying official documents and compiling errors
Open the file tsconfig.json, check the compilation environment, and change Es5 to ES6
