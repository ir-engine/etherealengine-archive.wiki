## Writing Composable, Extensible and Testable Functions

In all cases. it is best to write lots of small functions, rather than large functions or classes. This allows us to easily create test cases for each function. These functions can then be overridden and extended by projects to enable easy modifications to the base functionality. The functional paradigm also enables a data-oriented approach.

Functions should not rely on external state where possible, such as mutating variables outside of the function's scope (see [Pure vs Impure Functions](https://www.freecodecamp.org/news/pure-function-vs-impure-function/)). The exception is when a function's purpose is to mutate state, such as a FLUX pattern receiver, a database mutation, or ECS interaction.

### Provide function-specific extensibility by introducing module exporters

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

      const result = addOne(1)
      assert.equal(result, 2)

    })

    // second test case
    it('should return NaN to non-number', () => {

      const result = addOne(undefined!)
      assert.equal(result, NaN)

    })

  })

})
```

An example of these stylings can be found as an initial draft at https://github.com/XRFoundation/XREngine/compare/network-action-receptors-follow-style-guide
