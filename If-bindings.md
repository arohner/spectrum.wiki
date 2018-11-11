This page describes type inference of conditional forms

Consider

```
1: (fn [x]
2:   (if (integer? x)
3:     (inc x)
4:     (pop x)))
```

With no other information, the type of x on line 1 is `any?`. Because of `integer?` check, we know that that the inc on line 3 is safe, so on line 3, `x` must be of type `integer?`. However, x can only be assumed to be an integer inside the :then branch of the if statement, so that type must not escape to update the fn parameter on line 1. 

Therefore, when doing type inference, we create synthetic :binding nodes on `:if` statements. All constraints applied to `x` in the :then branch are applied to the synthetic binding. When the inference walk is finished with the `if`, all constraints are `or`'d together, resulting in a type of `(or integer? (nilable IPersistentStack?))`