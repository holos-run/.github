# Contributing

## Sign off your commits

Every commit you contribute needs a sign-off. With it, you certify the
[Developer Certificate of Origin](https://developercertificate.org/): in short,
that you have the right to submit the change under the project's open source
license. Read the full text before you sign off.

Add the sign-off with the `-s` option:

```bash
git commit -s
```

This adds a line like this to the end of the commit message:

```
Signed-off-by: Your Name <you@example.com>
```

The email in this line must match the email of the commit's author. Upper and
lower case do not matter. A GitHub `users.noreply.github.com` address works
too, if it is also the author's email. Put the line in the last paragraph of
the message, with a blank line above that paragraph and none between the line
and others such as `Co-authored-by`. Sign off only for yourself.

If you commit in the GitHub web UI, GitHub adds the sign-off for you. This is a
GitHub setting, "Require contributors to sign off on web-based commits".

## Pull requests from a fork

Your first pull request from a fork waits for a maintainer to approve the
workflow run. Later pull requests can wait too, until one of yours is merged
into that repository. This is expected, and you do not need to do anything. A
sign-off check shows as pending until a maintainer approves the run.
