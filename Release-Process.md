### Edit version

`livekit/__init__.py`:
```diff
-__version__ = "0.2.0"
+__version__ = "0.3.0"
```
`setup.cfg`:
```diff
-version = 0.2.0
+version = 0.3.0
```

### Update CHANGES.md

Add a new version header under `[Unreleased]` with today's date
```diff
## [Unreleased]

+
+ ## [0.3.0] - 2022-05-27
```

Add a reference to the version diff at the bottom of the file, and update the `[UNRELEASED]` reference to `[new version]...HEAD`
```diff
-[Unreleased]: https://github.com/tradablebits/livekit-server-sdk-python/compare/v0.2.4...HEAD
+[Unreleased]: https://github.com/tradablebits/livekit-server-sdk-python/compare/v0.3.0...HEAD
+
+[0.3.0]: https://github.com/tradablebits/livekit-server-sdk-python/compare/v0.2.4...v0.3.0
```

Commit and tag the release:

```sh
git commit -am 'Release v0.3.0'
git tag -a v0.3.0 -m 'v0.3.0'
git push --atomic origin main v0.3.0
```


### Build
```sh
$ python -m build
```

### Upload to TestPyPi

```sh
$ twine upload -r testpypi dist/livekit_server_sdk_python-0.3.0*
```

Install the package in a different environment from testpypi and make sure it works.
It may take a few minutes for the package index to update.

```sh
$ python3 -m venv env
$ source env/bin/activate
# replace [new version] with the actual version:
$ pip install -i https://test.pypi.org/simple/ 'livekit-server-sdk-python==[new version]'
```

### Upload to PyPi

```sh
$ twine upload dist/livekit_server_sdk_python-0.3.0*
```

### Create the release on GitHub

Using GitHub CLI:
```sh
$ gh release create v0.3.0 --generate-notes dist/livekit_server_sdk_python-0.3.0*
```
This creates the release from the tag and uploads the build files in one command.