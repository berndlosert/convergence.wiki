# Important categories

- Let `Set` be the category of sets and functions.
- Let `SmGrp`, `Mon`, `Grp` be, respectively, the category of semigroups, monoids, groups and homomorphisms. 
- Let `Conv` be the category of convergence spaces and continuous functions.
- Let `ConvSmGrp`, `ConvMon`, `ConvGrp` be, respectively, the category of convergence semigroups, convergence monoids, convergence groups and continuous homomorphisms.
- For `S` an object of `SmGrp` (resp. `Mon`, `Grp`), let `S-Set` be the category of `S`-sets and equivariant functions, i.e. sets `X` equipped with a left `S`-action.
- For `S` an object of `ConvSmGrp` (resp. `ConvMon`, `ConvGrp`), let `S-Conv` be the category of `S`-spaces and continuous equivariant functions.

# Categorical properties of `S-Set`

- `S-Set` is isomorphic to the Eilenberg-Moore category of `T`-algebras where `T` is the monad `TX = S * X`.
- The forgetful functor `U : S-Set -> Set` creates limits and colimits.
- Limits in `S-Set` are computed pointwise. For example, the product of two `S`-spaces `X` and `Y` is just `X * Y` where the action is defined so that `s(x, y) = (sx, sy)`.




