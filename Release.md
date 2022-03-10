# Make a new release

1. Make sure all issues and pull requests are addressed, that should go into this version
1. Checkout the default branch

```console
git checkout main
```

3. Pull changes from the default branch

```console
git pull --prune
```

4. Bump the version in `setup.cfg`

```diff
diff --git a/setup.cfg b/setup.cfg
index 5d42c6c..f270632 100644
--- a/setup.cfg
+++ b/setup.cfg
@@ -1,6 +1,6 @@
 [metadata]
 name = w2w
-version = v0.1.1
+version = v0.2.0
 description = A python tool that ingests WUDAPT's Local Climate Zone information into WRF.
 long_description = file: README.md
 long_description_content_type = text/markdown
```

5.  Commit the changes with the following commit

```console
git add setup.cfg
git commit -m "v0.2.0"
```

6.  Create a new tag for the release

```console
git tag v0.2.0
```

7.  Build a source- and binary distribution

```console
python setup.py sdist bdist_wheel
```

8. Run `tox` one last time to make sure all tests pass

```console
tox
```

9. Upload to PyPi

```console
twine upload dist/*
```

10. Push the new release commit and tag directly to the default branch

```console
git push origin HEAD --tags
```

11. Check everything is okay ony PyPi
