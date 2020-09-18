## Preparation

- [ ] Open a "release X.Y" issue on GitHub, and copy-paste the content of this wiki. 
      That way you can tick off the checkboxes as they are completed.

- [ ] Run `python ci/headers.py src/core` to check that there are no missing headers in the C++ source files.

- [ ] Create local branch `rel-X.Y` (based on latest `master`) corresponding to the release number. Do not push to GitHub yet.


## Version file

- [ ] The current version of the project is stored in the [VERSION.txt](https://github.com/h2oai/datatable/blob/master/VERSION.txt) 
file. For the release, the version must be a plain dotted number such as `0.11.0`, without any extra suffixes.


## Documentation: release notes

- [ ] Find the file "release notes" file corresponding to the version being released. It should be in `docs/releases/vX.Y.0.rst`. Update the `.. changelog::` directive to include the version number and the release date. (Note: you would not be able to specify the wheels yet).

- [ ] In the same file, update the `.. contributors::` directive. In order to do this, run 