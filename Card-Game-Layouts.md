# Card Game Layouts

We talked about the different types of card games you could make (layout wise) on the home page. One hand: One field, One hand: Multifield, and Cast-On-Character games (Functionally characters you cast on are a "field" with one slot each.). For all intents and purposes Multihand: Anyfield functions the same as One Hand: Anyfield, except that you would have to make modifications to cards and deck draw in order to dictate which card gets drawn to which hand. [For Example: An enum of the hand the card can be drawn to when drawn if using one deck. If using a deck-per-hand, link the deck to the hand in the same way you would One Hand: One Field.]

Keep in mind, a field can have as many or as little card slots per field as you want, just make sure you double check that card placements scale as they should.

## One Hand One Field

This is the default layout you will be greeted with when opening CGCT. There is no game but a turn-end button, as the CGCT is not a game but a mechanic design tool and "starter pack". 

![image](https://user-images.githubusercontent.com/71370777/230735220-21487b54-c09e-42d7-be50-546f59835051.png)

## One Hand : Multifield

This is a slight modification of the One Hand One Field default scene. To restrict cards to certain field-types only, you may have the field check for valid placement type when the card tries to place, corresponding to some variable indicator of the card.

![image](https://user-images.githubusercontent.com/71370777/230735371-7f8dced0-3810-4f7d-bd48-6a27a1db9e15.png)


## Cast-On-Character

This is functionally identical to "One Hand: Multifield", except that the fields all have one card slot. You can have as many or as few fields per "player" as you want.

![image](https://user-images.githubusercontent.com/71370777/230735379-c55dfef1-7cce-456b-9418-4a081e4b3e51.png)
