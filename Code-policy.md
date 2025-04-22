# SMEFiT development guidelines

## Documentation

- Each new feature should be well documented, both the docstrings in the code and the documentation on the website. 

## Unit tests

- To test whether the code works as expected we rely on unit tests, which get triggered whenever you push. These make sure that the code actually produces the output we have specified beforehand.
- Tests may fail whenever new features have been implemented, in which case they must be updated to reflect these. 
- Tests can be run offline by running `pytest smefit_release/tests`

## Pull requests
- Pull requests require at least one reviewer in order to be approved
- Updating the documentation is part of the PR
- Avoid overly long pull requests to make them easy to review. It is better to open a handful of small PRs than one big one. 
- Please actively take part in reviewing: does everything work as expected? Has the documentation been updated? Do the tests pass?

## Releases

- New releases to pypi can be made [here](https://github.com/LHCfitNikhef/smefit_release/releases). 


