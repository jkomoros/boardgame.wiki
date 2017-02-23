This page is for worked examples of the state and policy objects necessary for very complex games to make sure the general policy design is general enough.

## Mysterium

```
type GameState struct {
  Round int
  UsedVoteTokens GrowableStack("VoteTokens")
  UnusedCrowTokens GrowableStack("Crows")
  UsedCrowTokens GrowableStack("Crows")
  AnswerPersonCards SizedStack("AnswerCards", numPlayers)
  AnswerRoomCards SizedStack("AnswerCards", numPlayers)
  AnswerWeaponCards SizedStack("AnswerCards", numPlayers)
  UnusedAnswerCards GrowableStack("AnswerCards")
  ClueCardDraw GrowableStack("ClueCards")
  ClueCardsDiscard GrowableStack("ClueCards") 

  //These are where the cards the users are guessing from during normal rounds go
  RoomCards SizedStack("LargeCards", numPlayers + 2)
  PersonCards SizedStack("LargeCards", numPlayers + 2)
  WeaponCards SizedStack("LargeCards", numPlayers + 2)

  //FinalCards are in the final round the numPlayers sets of room/weapon/person tracks everyone is guessing between
  FinalRoomCards SizedStack("LargeCards", numPlayers)
  FinalPersonCards SizedStack("LargeCards", numPlayers)
  FinalWeaponCards SizedStack("LargeCards", numPlayers)
}

type UserState struct {
  IsGhost bool
  //Hand of clue cards that we're considering, if we're the ghost.
  GhostHand GrowableStack("ClueCards", 7)
  //Cards that we've been given by the ghost this round as clues
  ClueCards GrowableStack("ClueCards")
  Color color
  ClairvoancyScore int
  //During normal rounds, the card in the track (e.g. Person, Weapon, Room) that we've voted on. In the final round, which track we've voted on
  Vote int
  //The tokens from OTHER players who have voted for or against our Guess
  OtherVoteTokens GrowableStack("VoteTokens")
  CapturedPersonCard GrowableStack("LargeCards", 1)
  CapturedRoomCard GrowableStack("LargeCards", 1)
  CapturedWeaponCard GrowableStack("LargeCards", 1)
  UnusedVoteTokens GrowableStack("VoteTokens")
}
```