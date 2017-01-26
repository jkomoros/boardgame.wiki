A scratch of how the go implementation of the ideas in Overall Design might go.

# Main implementation sketch

The boardgame package provides the following:

* A series of concrete structs to represent and manipulate key concepts, like Stacks
* Interface definitions to interact with those structs and other key methods
* Helper methods to do common operations in the cases where logic must be implemented outside of the package
* A server-in-a-box that takes configuration and runs a server to those specifications

The goal is that the user of the package, when creating a new board game, should only have to:

1. Define the UserStates that contain all of the game state
1. Define the Moves that may mutate the state, including FixUp moves
  1. Define the logic trees that take a proposed move and a game state and determine if the move is legal
  1. Define the mutations on state to apply if the move is legal
1. Define a server delegate that overrides or re-implements necessary parts of the server logic, if necessary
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

type EnumerableProperties interface {
    //In some of the generic methods in the library we'll want to get at various properties. This interface verifies
  //that we have a way to do that as a fallback. In many cases inside of routines you'd cast up to concrete type you know it is for convenience.
  Props() []string
  Prop(name string) {}interface
}

type Component interface {
  // Which deck this component comes from (making sure it's legal to put in a given Stack
  DeckIndex() int
  EnumerableProperties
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

type State struct {
  //Each time a move is applied, the version increments.
  Version int
  //Which version of the move/state schema for this game was active when this was saved. Hopefully helps at least flag when schema transitions are necessary later
  Schema int
  //The Delegate is a StateDelegate that knows how to do certain things, like LoadJSON()
  Delegate *StateDelegate
  //Where all semantic state is actually stored. Index 0 is GameMaster, all others are player states.
  States []UserState
}

func (s *State) JSON() []byte {
  //Returns a JSON blob where each State's output of JSON() is saved
}

func (s *State) CurrentPlayer() int {
  //Asks delegate which property in state (presumably somewhere in GameMasterState) is CurrentPlayer
}

func (s *State) LoadJSON(json []byte) {
  //TODO: would we actually want a global method to create a new State object from JSON?
  //Delegates to s.Delegate to ask it to figure out which structs to instantiate to inflate the given JSON
}

type UserState interface {
  //0 is GameMaster, and then from there all other players, 1-indexed.
  PlayerIndex() int 
  JSON() []byte
  EnumerableProperties
}

//TODO: sketch out Move interfaces are wired up. They need a JSON() method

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

#Persistence

The library handles persistence to a database, so as long as everyone only mutates things via defined Moves, everything should be consistent.

One approach would have been that every move has its own distinct table in the database. This would require some kind of struct tagging, which could be challenging.

Another approach is to just have a generic notion of a Move and State, that stores a JSON blob. Each Move/State knows how to produce a JSON blob, and inflate from a JSON blob, anyway, so we can rely on that. That means that the logic to handle changed schema has to be done on top of that, but in practice that would have been true anyway even if we stored everything the "right" way in the database. And further, we never need to search for specific properties within a Move or State, all we need is a handle to the right version.