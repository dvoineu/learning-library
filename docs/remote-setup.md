# Remote Setup

The local repository is ready. Create the remote repository as private by default.

## Recommended GitHub Settings

Repository name:

```text
learning-library
```

Visibility:

```text
Private
```

Do not initialize the GitHub repository with README, `.gitignore`, or license. This local repository already contains those files.

## Push After Creating Remote

Replace `<username>` with your GitHub username:

```bash
git remote add origin git@github.com:<username>/learning-library.git
git push -u origin main
```

If SSH is not configured, use HTTPS:

```bash
git remote add origin https://github.com/<username>/learning-library.git
git push -u origin main
```

## Safety Check Before Push

Run:

```bash
git status --ignored
git ls-files | grep -E '\\.(pdf|epub|mobi|azw3|djvu)$' || true
```

Expected:

- `_sources/` appears as ignored.
- The second command prints nothing.

## If A Book File Was Accidentally Staged

```bash
git restore --staged path/to/book.pdf
```

Then confirm `.gitignore` covers the file type before committing.

