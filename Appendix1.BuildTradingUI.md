#  Build Trading UI

## And Design Pro

The UI is built on top of And Design Pro. The following steps prepare prerequisites. 

```
#install nvm to manage multiple versions of node js
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
nvm install 18.0
npm install --global yarn
```

## Scaffolding

```
yarn create umi tradui
cd tradui
yarn
export NODE_OPTIONS=--openssl-legacy-provider # need this for node 18 or need to downgrade to node 16
yarn start # open browser and visit http://localhost:8000
```

We would get a complete demo app for Ant Design Pro now. Let's start from adding backend to login page. 