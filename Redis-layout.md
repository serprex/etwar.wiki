First, go learn redis. Now then:

EX:ASDF for team specific values. X is a hexadecimal value, so Darkness is A, Time is B, Aether is C. There is no E0 because Team Underworld never again

EX:VAULT is a hash of vault, salvage, discard, discardpool, salvagepool, discardcount, salvagecount. Invariant: Y is a subset of Ypool. Y must contain Ycount cards by deadline. Sort of breaks when factoring in transmutation, anyways tool figures out if supplied discard/salvage are legal

EX:DECKS is a list. 0 is General deck, etc. Deck format is going to be RLE encoded (steal code from oetg's etgutil)

EX:SIDES is the sideboards of EX:DECKS, EX:DECKS contains both deck & sideboard combined. EX:SIDES is used to split sideboard & decks in interface

Need somewhere to store relic count, dirk count. Could be more fields in VAULT hash

Public information for standings:
Sum size of EX:VAULT vaults, include discardcount, salvagecount

Random idea: EX:R:ASDF to save data between rounds. This could be used to generate decklists used by players from previous rounds