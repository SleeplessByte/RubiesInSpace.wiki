You can get the Stardate by calling `Space.stardate( t )` and it will give you the star date for that [[Step]]. 

### The Algorithm

The Stardate is formed by

1. Take the [[Universe|Space Generation]]'s `:stardate`.`:century` * 10
2. Add the [[Universe|Space Generation]]'s `:stardate`.`:season`
3. Subtract 200
4. Multiply all by 1000
5. Add `t` / 10

### Pronunciation
`41014.2` is `four-one-o-one-four-point-2`

### Reasoning
I want the Stardate to be a five-digit-dot-one-digit-number as in the newer StarTrek series. 
In these the stardate `ABCCC.D` would indicate 

- `2Ath` century
- `Bth` season
- `CCC` point in timeline (between 000 and 999, to indicate time of events)
- `D` day in the episode

### Example
Let `t = 142`

1. `24 * 10` = `240`
2. `240 + 1` = `241`
3. `241 - 200` = `41`
4. `41 * 1000` = `41000`
5. `41000 + 14.2` = `41014.2`

### Universe Values
At the time of writing

- `:stardate`.`:century` => `24`
- `:stardate`.`:season ` => `Space::VERSION`