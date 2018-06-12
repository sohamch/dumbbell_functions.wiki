Welcome to the dumbbell_functions wiki!
# Representations of states and jumps
Please refer to the module _representations.py_ for reference
### Representation of interstitial dumbbells
<p>Every interstitial dumbbell can be represented in terms of its location in a crystal and an orientation vector associated with it. The python objects that represent interstitial dumbbells in this code have the following `namedtuple` format:</p>
<p> `dumbbell(i, o, R)` </p>
Here `i` is the basis site (in unit cell coordinates) for the working sublattice where the dumbbell is located. `R` is the lattice vector (in lattice coordinates) which points to the unit cell that contains the dumbbell.

### Representation of solute-dumbbell pairs
In a similar manner, we can represent solute-dumbbell pairs as:
`SdPair(i_s, R_s, db)`
Here i_s and R_s carry the same meaning as explained above and give the location of the solute. db is the dumbbell object that is paired with the solute. Note that if `i_s=db.i` and `R_s=db.R`, i.e, if the solute and the dumbbell are at the same location, we have a mixed dumbbell.

### 