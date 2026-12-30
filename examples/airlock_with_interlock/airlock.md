# The airlock

An airlock has two doors, an inner door and an outer door. Each door is shut, ready or open. A ready door may open, but it is not open yet. At the start, both doors are shut.

## Use
- Somebody works the inner door.
- Somebody works the outer door.

## Criteria
- **AC1** A shut door gets ready. (P1)
  - If the door is shut and the other door is not open, it becomes ready.
  - If the door is shut and the other door is open, it stays shut.
- **AC2** A ready door is opened. (P1)
  - If the door is ready and the other door is not open, it becomes open.
  - If the door is ready and the other door is open, it stays ready.
- **AC3** An open door is shut.
  - If the door is open, it becomes shut.

## Promises
- **P1** The two doors are never both open.

## Not in this plan
- What has to be checked before a door gets ready.
- The air between the two doors.
