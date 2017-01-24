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

Crazy exploration

```
//... but then what's the point of Component if it's just convenience wrappers around a struct?
type Component struct {
  storage interface{}
}

func (c *Component) String(prop name) string {
  //Use reflection to find the field called "prop" in struct
}

```

## Other crazy idea

What if we heavily relied on Go Generate. You define different types of components in a config file, and then receivers that assume that it exists. And then you call go generate and we create all of those configged components for you.


## Thoughts

It seems like every crazy idea I'm coming up with is working around Go's type system. Ultimately every project will have its own base types that follow generic conventions, with only some helpers that come from the shared library. Maybe a better goal is a toolkit that you can fork to create your own library by modifying all of the examples. 

## Relying on json package?

The components config is likely just a big json blob anyway. The library user could define their config object in JSON then define the hierarchy of components that it's expected to parse into as their main way of wiring up the various components in the ComponentChest. Similarly, the canonical representation of a State is a json blob anyway,so you'd define your State hierarchy once, too.

Which methods are actually useful to share across implementations? There aren't TOO many, and many of them are interfaces. 

```
type GameState interface {
  NumPlayers() int
  State(player int) UserState 
}

type UserState interface {
  //Ints returns all string keys that will return an int property
  Ints() []string
  Floats() []string
  Strings() []string
  Int(name string) int
  Float(name string) float
  String(name string) string 
}
```

http://tinystruggles.com/2015/08/29/golang-code-reuse.html
http://jmoiron.net/blog/idiomatic-code-reuse-in-go/


```

type Deck []Component

type Stack interface {
  Len() int
  ItemAt(index int) Component
}

type stackImpl struct {
  deck *Deck
  indexes []int
}

type Component interface {
 Type() string
 Values() interface{}
}

type MyUserState struct {
  MyStack stackImpl
} 

func NewMyUserState() *MyUserState {
  return &MyUserState{
    MyStack : stackImpl{
      deck : ComponentChest[CONTRACT_CARDS]
    }
  }
}

```