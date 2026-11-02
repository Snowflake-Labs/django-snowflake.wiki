This document explains how to prepare for the next feature release of Django
(currently every 8 months). It includes how to rebase a branch of
[the Django fork](https://github.com/Snowflake-Labs/django)
(`Snowflake-Labs/django`) onto its corresponding upstream Django branch, resolve
conflicts, and account for tests or features that Django adds along the way.

The examples below use `snowflake-6.2.x`, but the same steps apply to any of the
fork's branches.

## Add the upstream remote

If you haven't already, add `django/django` as a remote of your clone of the
Django fork:

```bash
git remote add upstream https://github.com/django/django.git
git fetch upstream
```

## Choose the right upstream branch

Which upstream branch to rebase onto depends on where Django is in its release
cycle:

- Once Django creates a `stable/X.Y.x` branch for a release, rebase the matching
  `snowflake-X.Y.x` branch onto it, e.g. `upstream/stable/6.2.x`.
- Before that branch exists, while the next feature release is still under
  development on `main`, rebase onto `upstream/main` instead.

> **When is a new stable branch created?** A new Django stable branch is created
> right before the alpha release, about 2½ months before the final release; see
> the [Django 6.2 roadmap](https://www.djangoproject.com/download/6.2/roadmap/).
> At that point, you should duplicate the `snowflake-6.2.x` branch of the Django
> fork as `snowflake-7.0.x` and start rebasing it on Django's `main` branch.

## Rebase

```bash
git checkout snowflake-6.2.x
git rebase upstream/main  # or upstream/stable/6.2.x
```

If it applies cleanly, skip ahead to
[Handling test failures](#handling-test-failures). Otherwise, Git stops at each
conflicting commit for you to resolve.

## Resolving conflicts

Most conflicts happen because a patch commit in the fork modifies a test file
(to adjust a schema or introspection test for Snowflake, add `null=True` to a
`GeneratedField`, etc.) and upstream Django has since changed the same lines,
e.g. to add a new assertion or rename something the patch touches.

Resolve these the same way you would any rebase conflict: edit the file to
combine both changes, `git add` it, and `git rebase --continue`.

## Push the rebase

A rebase rewrites commit hashes, so a force push is required to update the Django
fork:

```bash
git push origin snowflake-6.2.x --force
```

This assumes that `origin` is `Snowflake-Labs/django`.

## Handling test failures

A clean (or now-resolved) rebase only means Git found no *textual* conflicts. It
doesn't mean the branch still passes on Snowflake: Django may have added new
features or tests that no patch commit touches, so Git has no reason to stop and
ask you about it.

After you complete the rebase of the Django fork, rebase the corresponding
django-snowflake branch (e.g.
[`django62` for Django 6.2](https://github.com/Snowflake-Labs/django-snowflake/tree/django62))
on the latest `master` and force push it.

Observe any failing tests. You may need to amend the Django fork:

- Amend an existing commit if the fix is in the same category (e.g. amend the
  commit titled "Adjusted schema tests for Snowflake" if Django adds a new schema
  test that needs the same adjustment).
- Remove commits if they are obsolete.
- Add new commits to fix new problems.

Or, you may need to amend the django-snowflake branch:

- Make all changes that are required to pass the test suite in the first commit,
  "Update to Django X.Y". This commit:
  - Sets `__version__` in `django_snowflake/__init__.py` to `X.Ya0`. The backend
    raises `ImproperlyConfigured` on import if this doesn't match the installed
    version of Django.
  - Updates the `ref` of the Django fork in `.github/workflows/tests*.yml` to
    `snowflake-X.Y.x`.
  - Updates the Django classifier and requirement in `pyproject.toml`.
  - Updates `django_snowflake/features.py`, adding new
    `django_test_expected_failures` and `django_test_skips` entries with an
    explanation of each, and setting new `DatabaseFeatures` flags.
  - Updates the version numbers in `README.md` and `CHANGELOG.md`.
- Then add commits that add support for new features or that replace workarounds
  in django-snowflake with new Django APIs.
- After the new Django feature release is issued, follow the
  [branch policy](Release-process#branch-policy) to create the stable branch
  for the previous release, then merge this branch. Don't squash commits when
  merging!