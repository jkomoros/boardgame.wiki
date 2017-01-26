A scratch of how the go implementation of the ideas in Overall Design might go.

# Main implementation sketch

The boardgame package provides the following:

* A series of concrete structs to represent and manipulate key concepts, like Structs
* Interface definitions to interact with those structs and other key methods
* Helper methods to do common operations in the cases where logic must be implemented outside of the package
* A server-in-a-box that takes configuration and runs a server to those specifications

The goal is that the user of the package, when creating a new board game, should only have to:

1. Define the UserStates that contain all of the game state
1. Define the Moves that may mutate the state, including FixUp moves
  1. Define the logic trees that take a proposed move and a game state and determine if the move is legal
  1. Define the mutations on state to apply if the move is legal
1. Define client-side view rendering code that takes a GameState and renders the view
1. Define the client-side logic that determines where in the views to attach event handlers that will be how the user proposes moves when they are useful
1. If animations are desired, write the client-side logic to animate state from one place to another, possibly by relying on client-side helper libraries

In particular, the Move{Legal,Apply} logic should only have to be defined once to run everything cohesively both on server and client.

```

// ******** boardgame/main.go *******

type Stack struct {
  //The index into the ComponentChest for the deck this comes from; the "type" of the stack's members
  DeckIndex int
  //The indexes into the given Deck
  Indexes []int
}

//One example stack manipulation method. Before a component is allowed to be inserted, we verify that its DeckIndex matches the type of the stack.
func (s *Stack) InsertComponentAt(c Component, index int) {
  //Implementation
}

func (s *Stack) ComponentAt(index int) Component {
  //Gets the real component at the given index, by indexing into ComponentChest
}

func (s *Stack) Len() int {
  //Impl
}

func (s *Stack) Components() []Component {
  //Gets all components referred to in the stack right now.
}

type Component interface {
  // Which deck this component comes from (making sure it's legal to put in a given Stack
  DeckIndex() int
  //In some of the generic methods in the library we'll want to get at various properties. This interface verifies
  //that we have a way to do that as a fallback. In many cases inside of routines you'd cast up to concrete type you know it is for convenience.
  Props() []string
  Prop(name string) {}interface
}

//A top-level helper function to make it easier to cast properties to the expected type
func IntProp(propValue {}interface) int {
 //Cast to int or panic
}

type Deck interface {
  //The index of the deck in ComponentChest
  Index() int
  Len() int
  ComponentAt(index int) Component
}

//Maybe we should have strings as keys for component chests, and decks. That would allow us to also call into properties on a ComponentChest, so people could grab the direct one if they wanted (how often would they do that?)
type ComponentChest interface {
  Deck(index int) Deck
  Len() int
}

//AssetRecords point to where information about the visual asset is that shows this component. This information is not semantic, only necessary for views, but it is sufficiently necessary that it is factored out.
type AssetRecord struct {
  //url of the asset, e.g. "contract-card/01.png"
  Asset string
 /// Actually, this shoudl be factored out; there should be a DeckAsset and then a secret SpecificAsset that isn't known unless the asset ID is.
  BackAsset string
 //TODO: some way to have different assets for different DynamicStates.
  Height int
  Width int
}

type AssetManager interface {
  BaseAssetRecord(DeckIndex int) *AssetRecord
  AssetRecord(DeckIndex int, Index int) *AssetRecord
}

//TODO: how do we globally config where ComponentChest and AssetManager are? I guess they're configured at init time into the global coordinator?

//****** mygame.go *******

func ContractCardStack(components []Component) []ContractCard {
  //If you're constantly iterating over reified components, you might write a converter like this
  //that takes a slice of generic components and returns a slice where they're all cast to the specific type
  //So that you can access their other properties.
}

//An example of a concrete type of Component specific to this game
type ContractCard struct {
  FromCity string
  ToCity string
  Value int
}

func (c *ContractCard) Props() []string {
  //A helper for you to implement the Prop interface. Uses struct/tag based reflection on the given struct.
  //If you care about performance, you'd implement this custom, e.g. return []string["FromCity", "ToCity", "Value"]
  return componentPropsHelper(c)
}

func (c *ContractCard) Prop(name string) {}interface {
  return componentPropHelper(c, name)
}


```

# Previous explorations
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

## What are our goals?

At a high level, implementing a new game consists of:

1. Formalizing the component list
2. Formalizing the shape of GameMaster and all player states (the properties and stacks they have)
3. Enumerating all of the possible Moves, including the Legal() and Apply(), where Apply() in particular relies on modifications only by well-tested Stack manipulation and transfer code.
4. Writing the client-side view logic that takes a state and renders it with all of the correct assets and locations
5. Writing the logic to tie to client-side views that will propose a specific move

And everything else is hopefully done for you.

This implies:

1. complex logic, like component moves from one stack to another, rely on heavily-tested logic and don't need to be reimplemented
2. Duplicating logic (especially Move.Apply() and Move.Legal() is easy on server and client; it need be composed and tested only once. 
3. Common sub-sets of IsLegal calculations, like IsCurrentPlayer are easy to reuse
3. Logic to persist to database is generalized as long as someone writes States and Moves according to the limitations
4. Much of the mundane machinery (e.g. checking for moves made, transporting moves to client, applying them to local state, which drives animations and view changes, handling user inputs, storing things in a service worker, dealing with flaky networks, e-mailing absent players)


```
type UserState interface {
 Marshal() []byte
 UnMarshall([]byte)
}

type Stack interface {
  //All components in this Stack must have the given type
  ComponentType() string
  Len() int
  ItemAt(index int) Component
  RemoveItemAt(index int) Component
  InsertItemAt(index int) Component
}

type Component interface {
  Type() string
  //Returns a struct with the underlying values
  Values() interface{}
}
```

