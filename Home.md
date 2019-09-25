Welcome to the Sn4A wiki!

Win10 build

在大神们的基础上克隆了这个版本自嗨！

1 win10 安装 cmder、git、torisegit

2 win10下安装ubuntu子系统

3 cmder打开

4 bash 进入linux

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a# ./prepare --all`

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a# cd environments`

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# dir

desktop  embedded  web

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# cd desktop

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop# dir

node_modules

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop# dir

node_modules

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop# cd..

cd..: command not found

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop# dir

node_modules

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop# cd ..

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# dir

desktop  embedded  web

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# mkdir node_modules`

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# dir

desktop  embedded  node_modules  web

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# cd node_modules`

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/node_modules# npm init -f

npm WARN using --force I sure hope you know what you are doing.

npm ERR! Linux 4.4.0-17134-Microsoft

npm ERR! argv "/usr/bin/node" "/usr/bin/npm" "init" "-f"

npm ERR! node v6.17.1

npm ERR! npm  v3.10.10


npm ERR! Invalid name: "node_modules"

npm ERR!

npm ERR! If you need help, you may report this error at:

npm ERR!     <https://github.com/npm/npm/issues>


npm ERR! Please include the following file with any support request:

npm ERR!     /mnt/d/cmder/sn4a/environments/node_modules/npm-debug.log

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/node_modules# npm install nw-builder --save-dev`


[             .....] | extract:nw-builder: sill doParallel extract 210


npm WARN enoent ENOENT: no such file or directory, open '/mnt/d/cmder/sn4a/environments/package.json'

npm WARN environments No description

npm WARN environments No repository field.

npm WARN environments No README data

npm WARN environments No license field.

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/node_modules#

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop/node_modules# cd ..

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop# dir

node_modules

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/desktop# cd ..

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# npm init -f`

npm WARN using --force I sure hope you know what you are doing.

Wrote to /mnt/d/cmder/sn4a/environments/package.json:

{
  "name": "environments",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "dependencies": {
    "nw-builder": "^3.5.7"
  },
  "devDependencies": {},
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}


`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# npm install formidable --save`

environments@1.0.0 /mnt/d/cmder/sn4a/environments
└── formidable@1.2.1

npm WARN environments@1.0.0 No description

npm WARN environments@1.0.0 No repository field.

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# cd node_modules`

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/node_modules# npm install nw-builder --save-dev`

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments/node_modules# cd ..`

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a/environments# cd ..`

`root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a# ./build --platform=desktop/win/64`

Zipping src/widgets.js

Zipping src/xml.js

Zipping src/ypr.js

Zipping version

desktop/win/64

Removing temporary files...

Copying license file over...

Done!

root@LAPTOP-PI2JTOFN:/mnt/d/cmder/sn4a#