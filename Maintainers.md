This page contains information for maintainers of django-snowflake.

# Release instructions

1. Bump version in `django_snowflake/__init__.py`.
2. `git tag --message="Tag 6.1.1" --sign 6.1.1`
3. `git clean -dfx`
4. `python -m build`
5. `twine upload dist/*`
6. `git push origin --tags`