# The parcel locker
## Use
- Somebody types the right code. The door can open or refuse.
- Somebody types a wrong code. The door can refuse.
- Somebody closes the door. If it is closed already, nothing happens.
- The screen greets the person in front of it.

## Criteria
- **AC1** The right code opens the door. (P1, P4)
  - If the door is closed and not locked, it opens and says that the code was right. The count of wrong codes starts again at none.
  - If the door is open already, and not locked, nothing happens.
- **AC2** A wrong code is counted.
  - If the door is closed and not locked, it refuses and says that this try counted. There is one more wrong code now.
- **AC3** Three wrong codes lock the door, and it stays locked. (P2)
  - If somebody types a wrong code then, the door refuses, and says that this try didn't count.
  - If somebody types the right code then, the door says the same.
- **AC4** The screen greets with friendly words. (P3)
- **AC5** If somebody types a wrong code while the door is open, and not locked, nothing happens.
## Promises
- **P1** The door never opens for a wrong code.
- **P2** A locked door never counts a code.
- **P3** The greeting is always friendly.
- **P4** A locked door is never open.

## Not in this plan
- Who unlocks a locked door.
- Which parcel lies behind the door.
