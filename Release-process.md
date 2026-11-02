## Supported versions

django-snowflake follows Django's
[supported versions policy](https://docs.djangoproject.com/en/dev/internals/release-process/#supported-versions-policy).

The `master` branch of django-snowflake follows the most recent
[feature release](https://docs.djangoproject.com/en/dev/internals/release-process/#term-Feature-release)
of Django and gets all new features and non-critical bug fixes.

Security fixes and data loss bugs will also be applied to the previous feature
release branch, and any other supported long-term support release branches.

As a concrete example, consider a moment in time between the release of Django
6.1 and 6.2. At this point in time:

- Features will be added to the `master` branch, to be released as
  django-snowflake 6.1.x.

- Security fixes and bug fixes for data loss issues will be applied to `master`,
  `stable/6.0.x`, and any active LTS branches (e.g. `stable/5.2.x`). They will
  trigger the release of 6.1.x, 6.0.y, and 5.2.z.

The minor release number of Django doesn't correspond to the minor release
number of django-snowflake. For example, django-snowflake 6.0.1 isn't tied to
Django 6.0.1. It supports all Django 6.0.x releases.

See also
[Django's supported versions](https://www.djangoproject.com/download/#supported-versions).

## Snowflake version support

If a [Snowflake Behavior Change Bundle](https://docs.snowflake.com/en/release-notes/behavior-changes)
breaks django-snowflake, a fix will be backported to all currently supported
versions.

## Branch policy

After a new Django feature release (6.1, 6.2, 7.0, etc.), django-snowflake's
`master` branch starts tracking the new version following the merge of an
"Update to Django X.Y" pull request. Before merging that pull request, a branch
is created off of `master` to track the previous feature release. For example,
the `stable/6.1.x` branch is created shortly after the release of Django 6.2, and
`master` starts tracking the Django 6.2.x series.

The test suite for each feature release runs from the corresponding
`snowflake-X.Y.x` branch of
[Snowflake's Django fork](https://github.com/Snowflake-Labs/django).

## Handling backports

If a bug fix on `master` should be applied to one or more stable branches
according to the [supported versions policy](#supported-versions), note it in
the pull request description. Whoever merges the PR to `master` is responsible
for opening the backport PR against the stable branch(es). Prefix the PR title
with the branch name (e.g. `[6.0.x] ...`).