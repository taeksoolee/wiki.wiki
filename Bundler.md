# [Webpack](https://webpack.kr/)

# [Vite](https://ko.vitejs.dev/guide/)
> 18+ 20+ nodejs 버전이 필요하며, 일부 템플릿에는 더 높은 버전이 필요할 수 있다.

## Getting Started
```
npm create vite@latest my-app -- --template react
```

# [Turbopack](https://turbo.build/pack)

# [Rollup](https://rollupjs.org/)

# [Parcel](https://ko.parceljs.org/)
> Simple Bundler
```shell
# install
npm i -g parcel-bundler
# run
parcel index.html
parcel index.html --https # run with https
```
### 🔌 Static Plugin
1. install
```shell
npm i -D parcel-plugin-static-files-copy
```
2. Add package.json
```json
  "staticFiles": {
    "staticPath": "static"
  },
```


