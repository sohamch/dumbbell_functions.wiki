Welcome to the dumbbell_functions wiki!
# Representations of states and jumps
Please refer to the module _representations.py_ for reference
### Representation of interstitial dumbbells
Every interstitial dumbbell can be represented in terms of its location in a crystal and an orientation vector associated with it. The python objects that represent interstitial dumbbells in this code have the following `namedtuple` format:

`dumbbell(i, o, R)`

Here `i` is the basis site (in unit cell coordinates) for the working sublattice where the dumbbell is located. `R` is the lattice vector (in lattice coordinates) which points to the unit cell that contains the dumbbell.

_A note about orientations_

Since self-interstitial dumbbells have identical atoms at their ends, that means keeping everything the same in a self-interstitial dumbbell, if just the orientation is reversed, we get back the same dumbbell. This is why the orientations for a pure dumbbell are not allowed to become negative when a group operation or a jump is applied to it (read on further for more details).

When a mixed dumbbell is identified (see the next section), then the orientations can assume both positive and negative orientations of a given vector (180 degrees with respect to each other) since the dumbbell now has different atoms at its ends.

### Representation of solute-dumbbell pairs
In a similar manner, we can represent solute-dumbbell pairs as:

`SdPair(i_s, R_s, db)`

Here i_s and R_s carry the same meaning as explained above and give the location of the solute. `db` is the dumbbell object that is paired with the solute. Note that if `i_s=db.i` and `R_s=db.R`, i.e, if the solute and the dumbbell are at the same location, we have a mixed dumbbell.

### Representations of jumps

The orientation vector `o` of a dumbbell is imagined to contain one of the atoms at the head of it and the other atom at its tail. This means we can track the motion of the atoms in a dumbbell as they travel by tracking whether the atom at the head or the tail of an existing dumbbell at a given site jumps and 