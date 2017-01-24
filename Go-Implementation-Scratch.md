A scratch of how the go implementation of the ideas in Overall Design might go.

```

type Component []Deck

type Deck []Component

//type Component ... what?

chest = ComponentChest{
  Deck{
    Component{}
  },
}
```