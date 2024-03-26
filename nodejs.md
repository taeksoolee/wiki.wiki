## Tip

- es module에서 __dirname 선언
```js
import { dirname } from 'path';
import { fileURLToPath } from 'url';

const __dirname = dirname(fileURLToPath(import.meta.url));
```

# [express](https://expressjs.com/ko/)
> 가장 대중적이며 미들웨어 기반으로 개발할 수 있다.
```js
import express from 'express';

const app = express();
app.listen
```

# [fastify](https://fastify.dev/)
> 빠른 속도, 라우터에 스키마 정의할 수 있다.

# [hapi](https://hapi.dev/)

# [nestjs](https://nestjs.com/)
> Typescript 서버, express 또는 fastify 로 실행한다.