# The library book

A small, complete twin: a library that reminds a member about a late book. Here the software does a step by itself: the library looks for a late book and sends a reminder.

> - **P1** In the end, no book is late without a reminder.
> - **P2** A reminder always goes to the member who has the book.

## What `explore` says

![explore says HOLDS for the library book: P1 and P2 are kept, in every order of the steps](../../docs/assets/explore_library_book.svg)

<details><summary>The same as text</summary>

```text
✓ [HOLDS] library book: each promise is kept, in every order of the steps

  P1, P2 ✓ kept

  4 situations, 0 where a type cut the walk
  wrong answers tried:
    0 that people would hear and no promise forbids
    0 more where the walk would find something else
```

</details>

## What to look at

- **A promise about the end.** P1 begins with "In the end". In `book.json` it has `"when": "InTheEnd"`, so it counts only where the library has no work left.
- **A step of the software itself.** `LibraryReminds` has `"by": "Product"` in `book.json`. The other three steps are started by a member or by the day that passes. In [the parcel locker](../parcel_locker/), the door only answers what people do.
- **"Only once".** The fact `reminded` remembers that the library sent its reminder for this loan. That is how "only once for each loan" becomes a rule.

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/library_book
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

## The files

| File | What |
|---|---|
| `book.md` | The plan: one criterion and two promises |
| `library_book.blood` | The types, 22 lines |
| `book.json` | The rules |
| `library_book_tests.blood` | A test that the twin holds, and that a reminder that doesn't go to the member breaks P2 |
