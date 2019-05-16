### Enums

You can use Union Types as Enums, but they're not allowed to have any parameters. 
you should just associate it with `ENUM` type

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
