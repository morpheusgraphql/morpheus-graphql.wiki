### Enums

You can use Union Types as Enums, but they're not allowed to have any parameters.
Wrap them with `EnumOf` inside your `GQLType` definition.

```haskell

type instance KIND City = ENUM

data City
  = Athens
  | Colchis
  | Delphi
  | Ithaca
  | Sparta
  | Troy
  deriving (Generic, GQLType)

```
