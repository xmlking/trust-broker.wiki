#### NPM issue with bcrypt

`bcrypt` depended on `node-gyp`. please check windows prerequisite for [node-gyp](https://github.com/nodejs/node-gyp)

to start the server with node v0.12.7

  ```bash
  nvmw use node
  babel-node --stage 0 --harmony server.js
  ```

#### IntelliJ windows terminal issue: run this command first. 
cmd.exe /K "mode con:cols=500 lines=9999&cmd.exe"

#### openssl

set OPENSSL_CONF=<PATH_TO_OpenSSL_ON_WINDOWS>\OpenSSL\share\openssl.cnf