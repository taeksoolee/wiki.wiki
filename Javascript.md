## 🚌 APIs
> [mdn docs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API)

### Array

### Intl
- 국제화 표준을 위한 API로 formatter 등을 사용할 수 있다.

### 🤔 Temporal
- 날짜를 다루는 기능을 제공한다.
- `2024.01.01` 기준으로 3(실험적인)단계로 일반적으로 브라우저에서 사용할 수 없다.

## Libs
### UI
- [tooltip] [typpy.js](https://atomiks.github.io/tippyjs/)

### Utility
- [lodash](https://lodash.com/)
- [numeraljs](http://numeraljs.com/)

## 💡 Tip
### ❄️ object freeze
```js
const obj = { foo: 'bar' };

Object.preventExtensions(obj); // 속성 추가 금지
Object.seal(obj); // 속성 추가 및 기존 속성 삭제 금지
Object.freeze(obj); // 속성 추가 및 기존 속성 삭제, 변경 금지
```
