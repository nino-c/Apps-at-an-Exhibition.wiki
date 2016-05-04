# new motto 4/4/16 #

## The auto-starter ##
"You go there, and it just *does stuff."

- from start, cycle apps in some given ordering
  - 1 chosen by administrator for #1
  - thereafter by popularity
  - each app can specify amount of time until change
    - add col in postgres
- from the big-button, nav to listing of apps by most recent
  - with search
  - no more category-list page

# rules and recommendations #

## userapps ##

### _(for mathematical-artistic purposes)_

1. No use of `Math.random()`

### _(to avoid bugs with other frameworks)_
1. `Function()` with capital 'F' cannot be used due to namespace collision with angular
  - auto-replace with `MFunction` ?