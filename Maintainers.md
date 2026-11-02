This page contains information for maintainers of django-snowflake.

# Release instructions

1. Bump version in `django_snowflake/__init__.py`.
2. `git tag --message="Tag 6.1.1" --sign 6.1.1`
3. `git clean -dfx`
4. `python -m build`
5. `twine upload dist/*`
6. `git push origin --tags`

# The Django fork

Although Snowflake is a SQL database, it differs enough from the databases that
Django's test suite is designed for that running the tests with django-snowflake
requires some modifications that can't be incorporated upstream, such as:

- Modifying test models to suit Snowflake's restrictions, e.g. adding `null=True`
  to `GeneratedField`s, since Snowflake can't set a `NOT NULL` constraint on a
  virtual column, and removing dots from table names.
- Adjusting tests for behavior that differs from other databases, e.g. specifying
  a window frame for `LAST_VALUE`.
- Adapting the schema, migrations, and introspection tests for Snowflake.

These changes are maintained in a
[fork of Django](https://github.com/Snowflake-Labs/django/). Each Django feature
release has a corresponding branch in the fork. For example, for Django 6.1, the
branch is `snowflake-6.1.x`.

Periodically, each branch is manually rebased on the upstream Django branch to
pick up the latest changes. For example, `snowflake-6.1.x` is rebased on
Django's `stable/6.1.x` branch.

During the development of the next Django feature release, the fork's
corresponding branch is rebased on Django's `main` branch. For example, during
the development of Django 6.2, `snowflake-6.2.x` is rebased on Django's `main`
branch. The `snowflake-6.2.x` branch is used in the
["Update to Django 6.2" pull request](https://github.com/Snowflake-Labs/django-snowflake/pull/115)
to be merged upon the release of Django 6.2.

## Branch relationship summary

To summarize the relationship of each repository's branches:

| Django version | django-snowflake                                                      | Django fork       | Django upstream |
| -------------- | --------------------------------------------------------------------- | ----------------- | --------------- |
| 6.2.x          | [PR 115](https://github.com/Snowflake-Labs/django-snowflake/pull/115) | `snowflake-6.2.x` | `main`          |
| 6.1.x          | `master`                                                              | `snowflake-6.1.x` | `stable/6.1.x`  |
| 6.0.x          | `stable/6.0.x`                                                        | `snowflake-6.0.x` | `stable/6.0.x`  |
| 5.2.x          | `stable/5.2.x`                                                        | `snowflake-5.2.x` | `stable/5.2.x`  |