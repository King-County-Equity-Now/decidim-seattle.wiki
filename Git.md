# The seven rules of a great Git commit message
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with any punctuation
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

Here’s a model Git commit message:

```markdown
Short (50 chars or less) summary of changes

More detailed explanatory text, if necessary.  Wrap it to
about 72 characters or so.  In some contexts, the first
line is treated as the subject of an email and the rest of
the text as the body.  The blank line separating the
summary from the body is critical (unless you omit the body
entirely); tools like rebase can get confused if you run
the two together.

Further paragraphs come after blank lines.

  - Bullet points are okay, too

  - Typically a hyphen or asterisk is used for the bullet,
    preceded by a single space, with blank lines in
    between, but conventions vary here
```

## 5. Use the imperative mood in the subject line

### Definition

Imperative mood just means

> spoken or written as if giving a command or instruction.

A few examples:

```markdown
* Clean your room
* Close the door
* Take out the trash
```

Each of the seven rules you’re reading about right now are written in the imperative (“Wrap the body at 72 characters”, etc.).

### The imperative can sound rude

The imperative can sound a little rude; that’s why we don’t often use it. But it’s perfect for Git commit subject lines. One reason for this is that Git itself uses the imperative whenever it creates a commit on your behalf.

So when you write your commit messages in the imperative, you’re following Git’s own built-in conventions.

For example:

```markdown
* Refactor subsystem X for readability
* Update getting started documentation
* Remove deprecated methods
* Release version 1.0.0
```

Writing this way can be a little awkward at first. We’re more used to speaking in the indicative mood, which is all about reporting facts. That’s why commit messages often end up reading like this:

```markdown
* Fixed bug with Y
* Changing behavior of X
```

And sometimes commit messages get written as a description of their contents:

```markdown
* More fixes for broken stuff
* Sweet new API methods
```

### Get it right every time

To remove any confusion, here’s a simple rule to get it right every time.

**A properly formed Git commit subject line should always be able to complete the following sentence:**

* If applied, this commit will *your subject line here*

For example:

```markdown
* If applied, this commit will *refactor subsystem X for readability*
* If applied, this commit will *update getting started documentation*
* If applied, this commit will *remove deprecated methods*
* If applied, this commit will *release version 1.0.0*
* If applied, this commit will *merge pull request #123 from user/branch*
```

Notice how this doesn’t work for the other non-imperative forms:

```markdown
* If applied, this commit will *fixed bug with Y*
* If applied, this commit will *changing behavior of X*
* If applied, this commit will *more fixes for broken stuff*
* If applied, this commit will *sweet new API methods*
```

> **Remember:** Use of the imperative is important only in the subject line. You can relax this restriction when you’re writing the body.

## 6. Wrap the body at 72 characters

Git never wraps text automatically. When you write the body of a commit message, you must mind its right margin, and wrap text manually.

The recommendation is to do this at 72 characters, so that Git has plenty of room to indent text while still keeping everything under 80 characters overall.

## 7. Use the body to explain what and why vs. how

### Why is this change necessary?

This question tells reviewers of your pull request what to expect in the commit, allowing them to more easily identify and point out unrelated changes.

### How does it address the issue?

Describe, at a high level, what was done to affect change.

Good examples are:

```markdown
* Introduce a red/black tree to increase search speed
* Remove <troublesome gem X>, which was causing <specific description of issue introduced by gem>`
```

If your change is obvious, you may be able to omit addressing this question.

### What side effects does this change have?

This is the most important question to answer, as it can point out problems where you are making too many changes in one commit or branch. One or two bullet points for related changes may be okay, but five or six are likely indicators of a commit that is doing too many things.

This [commit from Bitcoin Core][1] is a great example of explaining what changed and why:

```markdown
commit eb0b56b19017ab5c16c745e6da39c53126924ed6
Author: Pieter Wuille <pieter.wuille@gmail.com>
Date:   Fri Aug 1 22:57:55 2014 +0200

   Simplify serialize.h's exception handling

   Remove the 'state' and 'exceptmask' from serialize.h's stream
   implementations, as well as related methods.

   As exceptmask always included 'failbit', and setstate was always
   called with bits = failbit, all it did was immediately raise an
   exception. Get rid of those variables, and replace the setstate
   with direct exception throwing (which also removes some dead
   code).

   As a result, good() is never reached after a failure (there are
   only 2 calls, one of which is in tests), and can just be replaced
   by !eof().

   fail(), clear(n) and exceptions() are just never called. Delete
   them.
```

This others commits are great examples too:

```markdown
Redirect user to the requested page after login

Users were being redirected to the home page after login, which is less
useful than redirecting to the page they had originally requested before
being redirected to the login form.

* Store requested path in a session variable
* Redirect to the stored location after successfully logging in the user
```

```markdown
Improve UX of RSS feed

When there is no article. A message should be displayed telling
the user that there are no items to import.
```

You should include a link to the issue in the commit message:

* Fix hotfixes
* Implement new features
* Close refactorings
* Solve features improvement
* Resolve bugfixes

```markdown
Fix: PMA-1654
```

[1]: https://github.com/bitcoin/bitcoin/commit/eb0b56b19017ab5c16c745e6da39c53126924ed6