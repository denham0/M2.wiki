# Code-breaking functionality changes

## Removed `changeRing` in favor of `sub`
Previously, `changeRing` was used to change the coefficient ring of the `Arrangement`. What we've done instead is overloaded the much more general `sub` method to allow you to, for instance, apply a `RingMap` to an `Arrangement`. The old functionality of `changeRing` can now be accessed as follows: If `arr` is an arrangement over `ZZ`, then we can change it to be over `QQ` by `sub(arr, QQ**(ring arr))`.

~~Since `changeRing` has been removed, we've also changed the functionality of `Arrangement ** Ring`, which previously was a synonym of `changeRing`. Now, `Arrangement ** Ring` is defined as `(arr, R) -> sub(arr, R)`.~~

The functionality of `Arrangement ** Ring` is now the same as it used to be. If you want to use `**` to change the ambient ring, you need to supply a `RingMap`. This conforms to the usual M2 behaviour of `**`.

GD: I think we should revisit this, since if an arrangement is defined over `ZZ[x,y,z]` then `** QQ` might be expected to give an arrangement over `QQ[x,y,z]`. 

AS: Fixed.

## Other
* `coefficients arr` now returns a matrix over `coefficientRing ring arr` rather than over `ring arr`.

# Other changes
* Added interface with `Matroids` package: Calling `matroid arr` will return the `Matroid` of the central arrangement `arr`.
* Added the ability to specify names of vertices when creating a graphic arrangement.
* Added `hyperplanes` as a synonym for `tolist`.
* Added `genericArrangement`
* Added `makeEssential`
* `circuits` now uses the `Matroids` package
* `orlikSolomon` now uses the new version of `circuits` by default. The old way can be accessed via the `Strategy=>Classic` option.
