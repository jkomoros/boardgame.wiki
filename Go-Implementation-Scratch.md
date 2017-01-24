A scratch of how the go implementation of the ideas in Overall Design might go.

```

type Component []Deck

type Deck []Component

type IntSlice []int

type Component interface {
  Ints() []string
  Strings() []string
  IntSlices() []string
  Int(prop name) int
  String(prop name) string
  IntSlices() IntSlice
}

//Hmm, but if we split out DynamicComponent then any Deck you'll have to know you have something that can be a DynamicComponent...
type DynamicComponent interface {
  Component
  SettableInts() []string
  SettableStrings() []string
  SetInt(prop name, val int)
  SetString(prop name, val string)
}

chest = ComponentChest{
  Deck{
    Component{}
  },
}
```