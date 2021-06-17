# Code-breaking functionality changes

## Removed `changeRing` in favor of `sub`
Previously, `changeRing` was used to change the coefficient ring of the `Arrangement`. What we've done instead is overloaded the much more general `sub` method to allow you to, for instance, apply a `RingMap` to an `Arrangement`. The old functionality of `changeRing` can now be accessed as follows: If `arr` is an arrangement over `ZZ`, then we can change it to be over `QQ` by `sub(arr, QQ**(ring arr))`.

Since `changeRing` has been removed, we've also changed the functionality of `Arrangement ** Ring`, which previously was a synonym of `changeRing`. Now, `Arrangement ** Ring` is defined as `(arr, R) -> sub(arr, R)`.

# Other changes
## Added interface with `Matroids` package