### Description

first move doesn't allow a sequence to move?
this was by word of mouth, i haven't been able to recreate it

Maybe JT9›redQ, possibling J near the right side (higher cascade index) to a Q near the left, not sure.
Maybe we can build a quick "does this game have this constraint" and scan through all 32000.

1. verify that we can click-to-move a sequence, when it is the first move of the game.
1. verify that we can drag-and-drop a sequence, when it is the first move of the game.

## Labels

TODO (4-priority) (drag-and-drop)

### Game State

possibilities to consider

```text
expect(game.print()).toBe(
	'' + //
		'                         \n' +
		' 5D*AS*TD QH QC 7D*AH*JD \n' +
		' 2D 8S TS 5S 4H 9D JC 8H \n' +
		' 4D 4S*AD*8C 3S KC 4C QS \n' +
		' 2H 3H 7S 7C KD 3D TC 9C \n' +
		' 6C 8D 5H AC 7H 6H KH    \n' +
		' 3C 6D JH 6S    5C QD    \n' +
		' 2S KS 9H 2C       JS    \n' +
		'                  >TH    \n' +
		'                   9S    \n' +
		' juice flash AD,AH,AS'
);
```

```text
expect(game.print({ includeHistory: true })).toBe(
	'' + //
		'                         \n' +
		' 5D AS TD QH QC 7D AH JD \n' +
		' 2D 8S TS 5S 4H 9D JC 8H \n' +
		' 4D 4S AD 8C 3S KC 4C QS \n' +
		' 2H 3H 7S 7C KD 3D TC 9C \n' +
		' 6C 8D 5H AC 7H 6H KH    \n' +
		' 3C 6D JH 6S    5C QD    \n' +
		' 2S KS 9H 2C       JS    \n' +
		'                   TH    \n' +
		'                   9S    \n' +
		' move 57 9S→TH\n' +
		':h shuffle32 30415\n' +
		' 87 57 '
);
```
