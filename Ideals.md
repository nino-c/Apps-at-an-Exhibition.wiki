# rules and recommendations #

## userapps ##

### _(for mathematical-artistic purposes)_

1. No use of `Math.random()`

### _(to avoid bugs with other frameworks)_
1. `Function()` with capital 'F' cannot be used due to namespace collision with angular
  - auto-replace with `MFunction` ?