django-snowflake uses the Django test suite, located in `django-repo/tests`. The
backend doesn't have a test suite of its own, so changes are tested by running
the relevant Django test apps.

The tests use the testing infrastructure that ships with Django. See
[Testing in Django](https://docs.djangoproject.com/en/stable/topics/testing/overview/)
for an explanation of how to write new tests.

## Running the unit tests

You'll need a Snowflake account with a running warehouse and a user that's
allowed to create databases, since the test runner creates (and later destroys)
a test database for each `DATABASES` alias.

First, [fork django-snowflake on GitHub](https://github.com/Snowflake-Labs/django-snowflake/fork).

Second, create and activate a Python virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Third, clone your fork and install it:

```bash
git clone https://github.com/YourGitHubName/django-snowflake.git
cd django-snowflake
pip install -e .
```

Next, get and install a copy of
[Snowflake's Django fork](https://github.com/Snowflake-Labs/django) next to the
`django-snowflake` checkout. This fork has some test suite adaptations for
django-snowflake. There is a branch for each feature release of Django (e.g.
`snowflake-6.2.x` below).

```bash
cd ..
git clone https://github.com/Snowflake-Labs/django.git django-repo
cd django-repo
git checkout -t origin/snowflake-6.2.x
python -m pip install -e .
python -m pip install -r tests/requirements/py3.txt
```

Then, create a test settings file, `django-repo/tests/test_snowflake.py`. If
you want to avoid putting credentials in the file, read them from the
environment:

```python
import os

DATABASES = {
    "default": {
        "ENGINE": "django_snowflake",
        "USER": os.environ["SNOWFLAKE_USER"],
        "PASSWORD": os.environ["SNOWFLAKE_PASSWORD"],
        "ACCOUNT": os.environ["SNOWFLAKE_ACCOUNT"],
        "SCHEMA": "SCHEMA",
        "WAREHOUSE": os.environ["SNOWFLAKE_WAREHOUSE"],
        "TEST": {"NAME": "TEST_DJANGO")},
    },
    "other": {
        "ENGINE": "django_snowflake",
        "USER": os.environ["SNOWFLAKE_USER"],
        "PASSWORD": os.environ["SNOWFLAKE_PASSWORD"],
        "ACCOUNT": os.environ["SNOWFLAKE_ACCOUNT"],
        "SCHEMA": "SCHEMA",
        "WAREHOUSE": os.environ["SNOWFLAKE_WAREHOUSE"],
        "TEST": {"NAME": "TEST_DJANGO_OTHER"},
    },
}
PASSWORD_HASHERS = ("django.contrib.auth.hashers.MD5PasswordHasher",)
SECRET_KEY = "django_tests_secret_key"
USE_TZ = False
```

Finally, set the `SNOWFLAKE_USER`, `SNOWFLAKE_PASSWORD` (a password or
programmatic access token), `SNOWFLAKE_ACCOUNT`, and `SNOWFLAKE_WAREHOUSE`
environment variables and run the test script in the Django repository:

```bash
./tests/runtests.py --settings=test_snowflake --parallel=1 basic
```

This runs the tests in `django-repo/tests/basic`. Without `--parallel=1`, the test
runner uses up to one process per CPU core and clones the test database for each
one.

> **Warning:** Don't try to invoke `runtests.py` without specifying any test apps
> (directories), as running all the tests at once will take hours.

Tests that can't pass on Snowflake are listed in `django_test_expected_failures`
and `django_test_skips` in `django_snowflake/features.py`. If a test fails, check
there for similar tests. If your change fixes an expected failure, the test run
reports an "unexpected success" until you remove the test from the list.

See also
[Django's guide to running its test suite](https://docs.djangoproject.com/en/stable/internals/contributing/writing-code/unit-tests/).