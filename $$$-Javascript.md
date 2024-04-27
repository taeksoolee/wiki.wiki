## 🚌 APIs
> [mdn docs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API)

### Array

### Fetch 
> [Docs](https://developer.mozilla.org/ko/docs/Web/API/Fetch_API/Using_Fetch)
```js
fetch('//path/url').then(res => res.json()) // Promise<Data>
``` 

### Intl
- 국제화 표준을 위한 API로 formatter 등을 사용할 수 있다.

### 🤔 Temporal
- 날짜를 다루는 기능을 제공한다.
- `2024.01.01` 기준으로 3(실험적인)단계로 일반적으로 브라우저에서 사용할 수 없다.

## Libs
### UI
- [tooltip] [typpy.js](https://atomiks.github.io/tippyjs/)

### Fetch
- [axios](https://axios-http.com/kr/docs/intro) - xhr 구현체
- [ty](https://github.com/sindresorhus/ky#readme) - fetch api 기반 구현체
- [alova](https://alova.js.org/) - 전략 패턴

### Utility
- [lodash](https://lodash.com/) - 다양한 유틸리티 제공 (lodash-es)
- [rxjs](https://rxjs.dev/) - Reactive js 구현체
- [validator](https://github.com/validatorjs/validator.js) - validator 유틸리티

### Time
- [moment](https://momentjs.com/)
- [dayjs](https://day.js.org/)
- [agojs](https://github.com/agojs/create-ago)

### Format
- [numeraljs](http://numeraljs.com/) - 숫자 포맷

### Visualization
- [d3](https://d3js.org/)
- [3d] [three](https://threejs.org/)
- [3d] [pixi](https://pixijs.com/)
- [3d] [babylon](https://www.babylonjs.com/)
- [animation] [gsap](https://gsap.com/)
- [chart] [chartjs](https://www.chartjs.org/)
- [chart] [amcharts](https://www.amcharts.com/)
- [chart] [highcharts](https://www.highcharts.com/)
- [chart] [apexachart](https://apexcharts.com/)

## 
- [stimulus](https://stimulus.hotwired.dev/)
- [angularjs](https://angularjs.org/) - angular 1.x

## 💡 Tip
### 객체를 Immutable하게 만드는 방법
```js
const obj = { foo: 'bar' };

Object.preventExtensions(obj); // 속성 추가 금지
Object.seal(obj); // 속성 추가 및 기존 속성 삭제 금지
Object.freeze(obj); // 속성 추가 및 기존 속성 삭제, 변경 금지
```

### fetch를 취소하는 방법
1. AbortController를 사용하여 요청 취소
```ts
AbortController.timeout = function(ms: number) {
  const abortController = new AbortController();
  setTimeout(() => abortController.abort(), ms);
  return abortController;
}

fetch('path/to/url', {
  // ...
  signal: AbortController.timeout(5000),
})
```
2. Promise.race를 사용하여 특정 시간 이후로는 응답을 하지 않도록 처리
```js
const result = await Promise.race([
  fetch('path/to/url', {
    // ...
  }),
  setTimeout(() => Promise.reject('요청 취소'), 5000),
])
```
