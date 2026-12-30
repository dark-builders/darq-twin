# What HOLDS means

In [the parcel locker](../examples/parcel_locker/), `explore` says:

```text
✓ [HOLDS] door: each promise is kept, in every order of the steps

  P1, P2, P4 ✓ kept

  5 situations
  wrong answers tried:
    12 that people would hear and no promise forbids

✓ [HOLDS] screen: each promise is kept, in every order of the steps

  P3 ✓ kept

  1 situation, 1 case
```

This page says what you can believe now, and what you still have to look at yourself.

## What it says

The tool tried every order of the steps that your data allows, and each single case alone, at the start. For an island that holds, all of this is true:

- **No promise breaks**, in any of these orders.
- **Nothing is open.** Wherever a step can happen, an entry says what follows. But an entry can say too little: see 2 below.
- **Nothing disagrees.** No two entries say different things about the same step in the same situation.
- **Each promise can break.** The tool also tried **wrong answers**: it changes one thing that the product answers or does, one at a time and only in memory. And it took away one criterion at a time. Each promise broke at least once. One that can't break proves nothing.
- **Each criterion counts.** Without it, the tool finds something wrong.
- **Everything is used,** each entry and each line of the notes.
- **The work of the product ends.** It doesn't go round in a circle, such as on, off, on, off. The same reminder again and again is no such circle, because it changes no fact. Only a promise can forbid that.
- **The tool came to the end.** No walk stopped at its limit of 200,000 situations. A big plan can be UNSURE for this, also if it is right.

If one of these isn't true, you read another word, and the reason. A twin holds only if each of its islands does. [The spec](../twin_tests/spec.md) has the exact list.

**A promise about silence can be UNSURE.** A wrong answer changes a value that an entry gives, and it never makes an entry speak that has no response. So it breaks such a promise only if a wrong fact leads to another entry that speaks:

- "After it asked, the flower pot stays silent" can hold. A note remembers that the person heard it. A pot that forgets that it asked asks again, and the promise breaks. So try such a promise before you drop it: [the guide](new-twin.md) has this one.
- "A locked door stays silent" can't hold if the promise looks only at the fact that the door is locked. No entry speaks there, so no wrong answer breaks it. Let a note remember what people heard before, such as three refused codes. Or write the promise about a part of an answer, as the parcel locker does: the locked door refuses and says that the try didn't count, and the promise forbids a locked door that counts one.

Write a promise about a part of an answer only for silence. A promise about facts, such as "a garage door never closes on a car", stays as it is. If you write it about the beep of the door, the twin holds, although a door can close on a car without a beep. If no wrong answer breaks such a promise, an entry often says too little: where the plan says "the door stays open", write that as `"next"`. [The guide](new-twin.md) shows how.

## What the numbers say

A number that is 0 is left out. So the door and the screen show only some of these.

- **5 situations:** a situation is every fact and every note at one moment. The door came to five: closed after none, one, two and three wrong codes, and open. This shows how big the island is, and not how good.
- **3 where a type cut the walk:** in 3 situations, a step asked for a value after the end of a list. The door and the screen have none. If a door bell counts "never, once, often", the list ends there. The tool comes to one more ring, but the type has no value for it, so this ring doesn't happen in the twin, and nobody knows what would follow. An island can hold with this number, if an entry in `"others"` asks for that value. Then ask if your list is long enough. If only an entry of a flow asks for it, you read UNSURE, also at a step of others. Don't move an entry into `"others"` only to see HOLDS: what your product remembers or answers belongs to a flow.
- **1 case:** an answer where no order matters. It was tried once, alone, at the start.
- **12 that people would hear and no promise forbids:** the tool made up these wrong answers, and they are not in your data. With each of them people hear something else than your plan says, and no promise breaks. The number alone is not good or bad, because some wrong answers do little harm.
- **16 where the walk would find something else:** no promise breaks for these wrong answers either, but the tool would find something else, such as a hole. The door and the screen have none, and [the tool's own spec](../twin_tests/) has some. `explore --long` doesn't list these.
- **No wrong answer was tried yet:** this stands in place of the two numbers. With HOLDS it means that there is nothing to make wrong: no flow and no single case gives a part of an answer or a new value. With UNSURE, a reason came before, or there is nothing to make wrong here either. The other words say nothing about wrong answers, because something is wrong already.

`explore --long` shows each of the 12, with the shortest way to hear it. This is one of them:

```text
  ▸ AC2, flow 1, entry 1 (locker.md:13) with "wrong" = "Three": after
    SomebodyTypesWrongCode · SomebodyTypesRightCode
```

This door is locked after the first wrong code, and no promise forbids that. If that would hurt somebody, write a promise against it.

## What it doesn't say

Here are nine kinds of plans that can hold, although a careful reader would say that something is missing. The tool doesn't warn you about them, so look yourself. The examples are about a library.

1. **A step that takes time is one moment.** The library sends a book to its other desk, and in the data the book jumps from one desk to the other. What does a member hear who asks while the book is on its way? The tool doesn't ask, because the data has no such moment. With a value `OnItsWay` in between, and the arrival as a step of its own, `explore` finds a HOLE at once. *Look:* for each step that takes time, ask what can happen before it is done. If something can, add a value for the time in between, and make the end a step of its own.
2. **Nobody says what the product answers.** "Members can wish for a book at any time." "While the desk is open, the library says that it will get the book." What does a member hear while the desk is closed? The tool doesn't ask, because the first sentence already is an entry for that situation. *Look:* for each step of others, ask what the product answers in each situation.
3. **A promise is about something that never happens.** "A lost book is never lent", but no step loses a book. The promise broke only for a wrong answer that the tool made up. With the forgotten step, it can break in the plan itself. *Look:* find the step that leads to what each promise forbids.
4. **Nobody gives an answer that the plan names.** The library can say "reserved", but nothing says when. *Look:* each name in `"answers"` also has to stand in a `"response"` of that step, in `"flows"` or in `"cases"`.
5. **A promise looks at one answer and forgets another one.** "Members never see a wrong day" is about the mail and the web page, but the notes look only at the mail. Then the page can show a wrong day, and the plan still holds. You read UNSURE only if the criterion for the page names this promise. *Look:* for each promise, name every answer where people can see it go wrong, and find each one in `"notes"`.
6. **A part is empty.** The criterion for returns has two flows: the book goes back to its shelf, and the next member hears about it. Nobody filled in the second one. The tool only notices if the whole criterion is empty. *Look:* search for a flow with an empty list of `"entries"`.
7. **A single case hides what comes later.** "The page of a new member says: no books" is a single case, so it is tried only at the start. Then the member borrows a book, and nobody says what the page shows now. *Look:* ask for each line in `"cases"` if the answer can change later. If it can, it belongs in `"flows"`.
8. **A part of an answer is missing.** A part that no entry names gets the first value of its list. The first reminder names its day, and in the second one somebody forgets it. If the list of days starts with `Today`, the forgotten day looks like a real one, and the plan holds. If it starts with `Unsaid`, the promise "each reminder names the right day" breaks. Without such a promise, the plan holds with both lists. *Look:* `schema` shows each list, and its first value has to mean "nothing". Another default in your types doesn't change that.
9. **"Nothing happens" is written as a change.** One criterion says that a late book gets a reminder. Another one says that nothing happens to a late book, and somebody writes that as `"next": {"late": true}`. For the tool this is a change, so it doesn't see that the two disagree. *Look:* an entry that says "nothing happens" has no `"next"` and no `"response"`.

## What it never says

`explore` knows your types and your data file, and nothing else. It doesn't open your plan, and it doesn't start your product. Each entry and each promise names its line in the plan, but the tool doesn't compare the two. So the data can fit together, and still say something else than the plan says, or than the product does.
