### Currency
```js
(123456789).toString().replace(/\B(?=(\d{3})+(?!\d))/g, ","); // 123,456,789
```