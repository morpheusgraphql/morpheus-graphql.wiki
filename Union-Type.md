type instance KIND Character = UNION



### Enums

You can use Union Types as GrqphQL Union Type, for it you should associate it with `UNION` type

```haskell

type instance KIND Character = UNION

data Character
  = MORTAL Mortal
    DEITY Deity
    CREATURE Creature
    deriving (Generic, GQLType)
```
