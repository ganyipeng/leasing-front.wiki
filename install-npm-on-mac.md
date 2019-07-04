
参考网址:
* https://blog.51cto.com/5052416/1979865
* https://www.jianshu.com/p/188166a113c1

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.6/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" 
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
```

* 解决网速慢问题
```
export NVM_NODEJS_ORG_MIRROR=https://npm.taobao.org/mirrors/node 
npm --registry=https://registry.npm.taobao.org
```