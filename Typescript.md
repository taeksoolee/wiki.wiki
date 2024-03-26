# Typescript
> 💡 [handbook](https://www.typescriptlang.org/ko/docs/handbook/)

### 🧩 Generic

### 🧩 Utility Types
> [Docs](https://www.typescriptlang.org/ko/docs/handbook/utility-types.html)
- `Partial<T>` : T 집합의 모든 property를 선택적(optional, ?)으로하여 새로운 타입을 생성
- `Required<T>` : T 집합의 모든 property를 필수(required)로 설정하여 새로운 타입을 생성
- `Readonly<T>` : T 집합의 모든 property를 읽기 전용(readonly)으로 설정한 새로운 타입을 생성 (새로운 타입 변수의 property는 재할당 될 수 없음)

- `Record<K, T>` : T property 값을 가지는 K 집합 타입을 생성

- `Pick<T, K>` : T 집합에서 K에서 설정한 K에 맞는 새로운 type을 생성
  ```ts
  interface Todo {
    title: string;
    description: string;
    completed: boolean;
  }

  type SimpleTodo = Pick<Todo, 'title' | 'completed'>;
  /**
  interface SimpleTodo {
    title: string;
    completed: boolean;
  }
  */
  ```
- `Omit<T, K>` : T 집합에서 K에서 설정한 K에 맞지않는 새로운 type을 생성
  ```ts
  interface Todo {
    title: string;
    description: string;
    completed: boolean;
  }

  type SimpleTodo = Omit<Todo, 'description'>;
  /**
  interface SimpleTodo {
    title: string;
    completed: boolean;
  }
  */
  ```

- `Exclude<T, ExcludedUnion>` : 유니온 타입 T에서 ExcludedUnion을 할당할 수 없는 유니온 타입을 생성
- `Extract<T, Union>` : 유니온 타입 T에서 Union을 할당할 수 있는 유니온 타입을 생성
- `NonNullable<T>` : T에서 null | undefined 를 제외하여 새로운 타입을 생성 (type NonNulable<T> = Exclude<T, null | undefined>)

- `Parameters<T>` : 함수 타입 T에 대해 매개변수에 사용된 타입들의 튜플 타입을 생성
- `ReturnType<T>` : 함수 타입 T에 대해 반환에 사용된 타입을 생성

### 🧩 satisfies operator
> `\>= v4.9`
```ts
const palette = {
    red: [255, 0, 0],
    green: "#00ff00",
    bleu: [0, 0, 255] //  ~~~~ The typo is now caught!
} satisfies Record<Colors, string | RGB>;
```

## Article
- [Article](https://velog.io/@jay/TS-4.9-satisfies)
- [PR](https://github.com/microsoft/TypeScript/pull/46827)

# 📚 Libs
- [type-fest](https://github.com/sindresorhus/type-fest#readme)
- [utility-types](https://github.com/piotrwitek/utility-types)