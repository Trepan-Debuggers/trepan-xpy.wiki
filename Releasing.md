# Look at the PyPI page for errors in documentation

Look at https://pypi.org/project/trepanxpy/ and check over the documentation.

# Get the latest sources:

```console
$ git pull
```

# Change version in trepanxpy/version.py:

```console
$ emacs trepanxpy/version.py
$ source trepanxpy/version.py
$ echo $__version__
$ git commit -m"Get ready for release $__version__" .
```

# Update ChangeLog:

```console
$ make ChangeLog
$ codespell ChangeLog
```

#  Update NEWS.md from ChangeLog:

```console
$ emacs NEWS.md
$ make check
$ git commit --amend .
$ git push origin HEAD # get CI testing going early
$ ./admin-tools/check-newest-versions.sh
```

# Make sure pyenv is running and check versions

```console
$ admin-tools/check-newest-versions.sh
```

# Python 3.6 to 3.10

```console
$ ./admin-tools/merge-for-3.6.sh
$ git commit && git commit .
$ make check
$ ./admin-tools/check-3.6-3.10-versions.sh
$ git push origin HEAD
```

# Python 3.3 to 3.5

```console
$ ./admin-tools/merge-for-3.3.sh
$ make check
$ ./admin-tools/check-3.3-3.5-versions.sh
$ git push origin HEAD
```

# Python 3.0 to 3.2

```console
$ ./admin-tools/merge-for-3.0.sh
$ make check
$ admin-tools/check-3.0-3.2-versions.sh
$ git push origin HEAD
```

# Check package from GitHub

Todo: turn this into a script in `admin-tools`

```console
$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
$ pyenv local 3.12.6  # or some other non-current version
$ pip install -e git+https://github.com/rocky/python3-trepan.git#egg=trepanxpy
$ trepanxpy --version
$ trepanxpy trepanxpy
$ pip uninstall trepanxpy
$ popd
```

# Make packages and install locally

```console
$ ./admin-tools/make-dist-3.0-3.2.sh
$ (cd dist && pip install *tarball* )
$ ./admin-tools/make-dist-3.3-3.5.sh
$ (cd dist && pip install *tarball* )
$ ./admin-tools/make-dist-3.6-3.10.sh
$ (cd dist && pip install *tarball* )
$ ./admin-tools/make-dist-3.11.sh
$ (cd dist && pip install *tarball* )
$ ./admin-tools/make-dist-newest.sh
$ (cd dist && pip install *tarball* )
```

# Check packages

```console
$ twine check dist/trepanxpy-$__version__*
```

# Release on GitHub

Goto https://github.com/rocky/python3-trepan/releases/new

Set the version, copy the `NEWS.md` item, and upload the binaries.

# Pull tag:

```console
$ git pull --tags
```

Now check the *tagged* release. (Checking the untagged release was previously done.)

Todo: turn this into a script in `admin-tools`

```console
$ git pull # to pull down the new tag
$ pushd /tmp/gittest
$ pip install -e git+https://github.com/rocky/python3-trepan.git@${__version__}#egg=trepanxpy
$ trepanxpy --version
$ trepanxpy trepanxpy
$ pip uninstall trepanxpy
$ popd
```

# Get on PyPI

```console
$ twine upload dist/trepanxpy-${__version__}*.{whl,gz}
```

Check on https://pypi.org/project/trepanxpy/

# Move dist files to the``uploaded`` directory

```console
$ mkdir dist/uploaded/$__version__/
$ mv -v dist/trepanxpy-${__version__}* dist/uploaded/$__version__/
```

# Bump version to dev

In `trepanxpy/version.py`, bump the number and add `.dev0`.