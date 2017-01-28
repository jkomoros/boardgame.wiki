This is a really hard challenge. This is a scratchpad to explore it.

The simplest possible thing is a thing where we do no optimistic UI changes until they are confirmed, and each time the server makes a move we simply cram in that new state config object and rely on Polymer databinding or React to propogate the changes. 

This has two problems: 1) hard to animate things, especially components that move X/Y 2) doesn't give us a good option of UI to show after a move is proposed but before the server confirms it.

To solve both of these two problems, however, requires a way more complex architecture. The moves have to be able to check legality (or likely legality) client-side. We have to be able to apply moves client-side.

One sketch of a solution:

We maintain the current state object, and a list of UserProposedMoves. These are moves that we know about that we've proposed.

We maintain a CanonicalState which represents the last thing we know the server knew. This could either be just literally the bytes it gave us, or a modified version of previous canonical that server told us about. 

We have a ComputedState, which consists of CanonicalState plus all ProposedMoves that have not yet been confirmed.

If one comes back failure, we have to roll back. If we can just cram back in the old CanonicalState, that's great--but only if we know how to do animations from cramming in a new canonical state. Otherwise we have to implement move undo logic which is really painful.

Every time the server tells us the canonical has changed, we re-apply all of our ProposedMoves to it again (skipping it silently but keeping it if our client side legality check fails). Whenever the server tells us one of our proposed moves was actually applied or failed, we remove it from our ProposedMoves queue.

Two things that have to be true:
1) We can do legality checks locally, with at least reasonable confidence
2) We have a way to do animations that diffs two state objects and does the right thing with animations, keeping track of which objects appear to be the same.

There will be SOME pattern that makes 2 true, and the other is challenging but not impossible.

For #1, all legality checks are written in Go. There are two: LikelyLegal, and Legal. LikelyLegal does the best it can without relying on state that might be hidden to it; Legal is the final answer. 

For example, if you have a move that is only legal if the current player is player #1 and GameState.SecretThing is not true, LikelyLegal would check if current player is #1, and Legal would check for that and also inspect GameState.Secret. The best practice would be that Legal calls LikelyLegal and if it's true does the final checks.  LikelyLegal must never have a false-negative, but is understood to sometimes have false-positives.

LikelyLegal and MakeMove are the implementations cross-compiled to JS via gopherjs. 

... Wait, in some cases Legal relies on state that *could* be hidden, but might not be to this user. If the Legal calculation took dependencies of properties it needed, and we could reason about those legality states, we might be able to do the most we could client-side.

So maybe the pattern is: the Legal check is one check. It describes the properties it needs access to. At call time we prepare a dict with all of the dependencies, flagging ones where we can only give a sanitized version. On the server, it never gets a sanitized version, so it is always the correct value. Client-side in some cases, it will only get a sanitized view of a property it needs--but in those cases, if any value is not fully available, the semantics are understood to be LikelyTrue--that is, no false-negatives, maybe false-positives.

Tooling would help here, to make sure that we know when the Legal check might end up in a state where important state won't be visible.

ideally the way the dependency description works is we describe the User.Property.Filter we're OK with. Even if we had access to he unfiltered data, it is filtered down to that in any case. If the data isn't available to provide it unfilled, we refuse to give it. That would help us reason about what information we *actually* need, and I imagine in the vast majority of cases we'd have everything we needed fully from state that we'd always have client-side--and tooling might help us confirm that.

_TODO: even if we do a User.Property.Filter thing, how do we specify the right user? Obviously GameMaster is easy--it's just user 0. But then we'd need maybe something like GameMaster, Me, Others. But what about games like Mysterium Ghost mode where some of the logic would be tied to not User #2 or "not me" but "user who is ghost, whether or not it is me"? Perhaps by allowing users to have names, and allowing speicifying users by index, name, or me/not-me would be enough._

Note that some moves have private info only visible to one user (like draw-top-card where only the user who drew the card knows what the card's value is). 

Another thought: we could have Move.IsLegal depend on declarative logical statements tied to specific properties (and potentially the outcome of calculations), and then be able to reason about when there ? where we can't get an asnwer, and if that matters. If the top-level thing is AND, and the first thing we don't know due to sanitizing, but the second one we know is false, then we can report false even though we don't know the first thing. This requires us representing the logic statements in a weird declarative form, and I can almost guarantee we'll have weird IsLegal logic that doesn't fit that way.

Another complication: in practice the IsLegal is a chain of logic, because if everything wants to check that the player proposing a move is the current player, then we want to factor that out into a sub-method they all rely on, OO style. That might also be possible if we represent the whole thing as a re-ified logic expression (possibly with parameterized function calls, which is an escape hatch for complexity)

# Logic engine

A few things that are nice about having a declarative logic engine: 
1) We actually might not need to use gopherjs, because the model transactions will be simple, and the logic engine can be evaluated anywhere (although we'll likely still need it for interesting/challenging helper functions, like TtR's Longest Train)
2) It's easier to reason about ACLs. A leaf logic expression of Property.Contains Deck[0][1] only works if the ACL is set to public or visible to that user, whereas Len would work as long as it's not set to private.
3) Logic engines (as long as expressions are immutable by the engine) make it easy to re-use logic like "Only Legal If Current Player", just by pointing to an existing expression.

Error messages could be hard. If a single required thing is not true, we obviously report that. But what if none of a list taht requires at least one is true?

Basic set up:
1) A logic expression has an Evaluate(state) which returns True, False, or Maybe. Maybe means the answer COULD be yes.
2) Logic expressions have a "Reason", which is used to produce an error message if it is false. The reason should be set at the lowest part of the tree where it makes sense. (So if you're checking for inequality, you'd set it at the Not that has the equality check underneath)
3) Leaf expressions consist of the following:
* Equality/Inequality - left and right can be a constant or a property expression

Property expressions take a string to evaluate against the state, and return an int, float, string, bool, or stack. There are also constant expressions. Property expressions might be "gameMaster.currentPlayer", or "player[0].cards.length". If the ACL of the given property is not enough to definitively say, the expression returns MAYBE.

Stack equality: Contains, DoesNotContain. (How to have this be for the component but also for dynamic state on component?). Also, CountEqual where it counts up the number of items in the Stack that match the Equality property. Necessary for TtR "are three locomotives showing? then clear all cards"

Conjunction expressions:
* AND - all must be true
* OR - at least one must be true
* NOT - flips the boolean value

Logic expressions are implemented as Structs in Go with Evalute methods, but they also can be serialized to JSON and evaluated in an engine in JS.

_TODO: Figure out how to generate error strings _

Logic need not just State object, but also a referenced to a bag of properties (basically the fields of the proposed Move). Those are the "arguments" to know if a given move is legal.

_TODO: the hardest illegal method I know so far is PlaceTrainkLink_

_TODO: explore carnivores being able to attack other animals in evolution, that seems pretty complicated_

#Moves engine

It seems like it makes sense to have moves not be generic code but also an expression that can be evaluated. That makes it easy to port to JS client-side, and also makes it much easier to rigorously reason about what moves do to various ACL'd properties.

Moves take a state and then apply a list of actions in order, some collection of:
* Increment or decrement a numeric property by a constant
* Set a property a constant
* Set a property to the value of another property
* Move a component at a specific or relative location in a stack to a specific or relative index of another stack
* Start or cancel a timer (with a certain starting value)

_TODO: audit move logic in TtR. Are there any examples where we need conditional logic? Presumably we're going to run into those very often, which breaks this model..._

#ACL information
For the moves and logic engine, it's important for a thing to know if a property it's reading is full information or sanitized (and to what degree). That implies some kind of metadata stored on the object. For Go, I think it makes the most sense to tag structs. But in JSON we'd need some other way to smuggle out the information--likely as a dict at the top of the UserState?