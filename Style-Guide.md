### Prefer functions over classes
- Easier to test
- Easier to extend
- Easier to integrate data-oriented paradigm (such as an ECS)

### Eliminate global scope and provide function-specific extensibility by introducing module exporters

```ts
const addOne = (i: number) => {
  return i++
}

const subtractOne = (i: number) => {
  return i--
}

export const CustomMathUtil = {
  addOne,
  subOne
}
```

Testing

```ts
describe('CustomMathUtil', () => {


  describe('addOne', () => {
    
    // first test case
    it('should add one', () => {

      assert.equal(addOne(1), 2)

    })

    // second test case
    it('should return NaN to non-number', () => {

      assert.equal(addOne(undefined!), NaN)

    })

  })

})
```
