# Typescript
> 💡 [handbook](https://www.typescriptlang.org/ko/docs/handbook/)

### 🧩 Generic

### 🧩 Utility Types
> [Docs](https://www.typescriptlang.org/ko/docs/handbook/utility-types.html)

### 🧩 satisfies operator
> `\>= v4.9`

## Article
- [Article](https://velog.io/@jay/TS-4.9-satisfies)
- [PR](https://github.com/microsoft/TypeScript/pull/46827)
  ```ts
  const palette = {
      red: [255, 0, 0],
      green: "#00ff00",
      bleu: [0, 0, 255] //  ~~~~ The typo is now caught!
  } satisfies Record<Colors, string | RGB>;
  ```

# 📚 Libs
- (type-fest)[https://github.com/sindresorhus/type-fest#readme]
- (utility-types)[https://github.com/piotrwitek/utility-types]