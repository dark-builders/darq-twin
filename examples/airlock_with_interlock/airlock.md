# The airlock

An airlock has two doors, an inner door and an outer door. Each door is shut, cleared or open. A cleared door is ready to open, but it is not open yet. At the start, both doors are shut.

## Use
- Somebody works the inner door.
- Somebody works the outer door.

## Criteria
- **AC1** A shut door is cleared. (P1)
  - If the door is shut and the other door is not open, it becomes cleared.
  - If the door is shut and the other door is open, it stays shut.
- **AC2** A cleared door is opened. (P1)
  - If the door is cleared and the other door is not open, it becomes open.
  - If the door is cleared and the other door is open, it stays cleared.
- **AC3** An open door is shut.
  - If the door is open, it becomes shut.

## Promises
- **P1** The two doors are never both open.

## Not in this plan
- What has to be checked before a door is cleared.
- The air between the two doors.
