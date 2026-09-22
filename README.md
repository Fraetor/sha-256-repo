# SHA-256 git repository on GitHub

GitHub is working on SHA-256 repository support ahead of Git 3.0
defaulting to it.

This repository is a SHA-256 repository, which you can check by cloning
it and seeing that the commit hashes are 64 characters long, rather than
the usual 40 for SHA-1.

```sh
git clone git@github.com:Fraetor/sha-256-repo.git
cd sha-256-repo
git show
```

That said, support does not seem to be complete yet. For example, the
[commit details pages][commit-details] returns a 404 error instead of
the expected content.

[commit-details]: https://github.com/Fraetor/sha-256-repo/commit/2a81a271071ad23e3248522f76822b62af2345c071a1b174a7d01cfca96dcd7c
