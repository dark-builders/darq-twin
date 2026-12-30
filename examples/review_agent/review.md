# The review agent

An AI agent reads each pull request and posts what it has found. It only gives advice: anybody can merge at any time, and nobody asks the reviewer.

## Use
- The author pushes a new commit, and it waits for the reviewer. After the merge, a push doesn't change the pull request any more, and nothing happens.
- Somebody merges the pull request, at any time, and only once.
- Reading can fail, but only while the reviewer reads.
- GitHub answers that the review is there. Without a new review, there is nothing to answer.
- The reviewer reads a commit, finds a bug or finds none, and posts its review.

## Criteria
- **AC1** Given a new commit, when it has been read, then GitHub shows the review on this commit.
- **AC2** Given a running review, when the author pushes, then the review still stands on the old commit. (P1)
- **AC3** Given a running review, when the author pushes, then the new commit gets a review, too, unless a newer one comes first. (P2)
- **AC4** Given a running review, when somebody merges and the review finds a bug, then there is an issue. The same is true if it found the bug first, and somebody merges before the review is on GitHub. (P3)
- **AC5** Given a posted review, when GitHub's answer gets lost, then the next try posts nothing again. (P4)
  - When GitHub answers, or when the next try finds the review there, the reviewer is done with this commit.
- **AC6** Given an issue about one commit, when the next commit has a bug, too, then that one gets its own issue. (P3)
- **AC7** Given a running review, when reading fails, because the AI model or GitHub doesn't answer, then the reviewer reads again. (P2)
- **AC8** The reviewer works on one commit at a time. (P2, P5)
  - If a commit waits and no review is running, it reads the newest one, also after a failure or a merge. A bug that it finds after a merge gets an issue, as in AC4. An older commit that it hasn't read gets no review.
  - It finds a bug in the commit that it reads, or it finds none.
  - If no commit waits, or a review is running, it doesn't begin. It finds nothing without reading, and posts nothing without a finished review.

## Promises
- **P1** A review stands on the commit that was read.
- **P2** The newest commit is always read, also after a merge or a failure.
- **P3** A bug in merged code gets an issue, because nobody looks at a closed pull request. Only if the review was there before the merge, it doesn't need one.
- **P4** Nothing is posted twice.
- **P5** Each commit that was read gets its review.

## Not in this plan
- A merge or a lost answer in the middle of posting. To post the review, to look if somebody merged, and to open an issue is one step here.
- How well the AI model reads, and the words of its review.
- A pull request that is closed without a merge, and several pull requests at once.
- A reviewer that crashes and forgets its work.
- Reading that fails each time. P2 counts on it that reading works at some time.
