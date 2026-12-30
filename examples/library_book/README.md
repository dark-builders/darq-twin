# The library book

The shortest complete twin in this repository: a library that reminds a member about a late book.

Here the software does a step by itself: the library looks for a late book and sends a reminder. In [the parcel locker](../parcel_locker/), the door only answers what people do.

| File | What |
|---|---|
| `book.md` | The plan: one criterion and two promises |
| `library_book.blood` | The types, 22 lines |
| `book.json` | The rules |
| `library_book_tests.blood` | A test that the twin holds, and that a reminder that doesn't go to the member breaks P2 |

## Run it

The example runs from a clone of this repository:

```sh
git clone https://github.com/dark-builders/darq-twin
cd darq-twin/examples/library_book
blood run -- explore
```

If your Blood is newer than the version that this repository names, it asks once if it may download that one. Answer `y`.

```text
✓ [HOLDS] library book: each promise is kept, in every order of the steps

  P1, P2 ✓ kept

  4 situations, 0 where a type cut the walk
  wrong answers tried:
    0 that people would hear and no promise forbids
    0 more where the walk would find something else
```

## What to look at

- **A promise about the end.** P1 says: "In the end, no book is late without a reminder." In `book.json` it has `"when": "InTheEnd"`, so it counts only where the library has no work left.
- **A step of the software itself.** `LibraryReminds` has `"by": "Product"` in `book.json`. The other three steps are started by a member or by the day that passes.
- **"Only once".** The fact `reminded` remembers that the library sent its reminder for this loan. That is how "only once for each loan" becomes a rule.
