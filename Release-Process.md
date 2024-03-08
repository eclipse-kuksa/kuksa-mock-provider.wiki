
# Decide on new version

Typically something like X.Y.Z

# Update Version in source code

* Update version in `setup.py`

# Perform Testing

At the moment not that well defined what tests to perform.
Minimum requirements:

* Make sure all docker container builds successfully. Merge/push the version update and make sure build succeeds for `main` for all of them
* Make sure Docker containers can be started.

# Create and push a tag

Use the form `X.Y.Z`

# Trigger docker containers for that version

Trigger workflow mock-provider

Make sure that a container is published at https://github.com/eclipse-kuksa/kuksa-mock-provider/pkgs/container/kuksa-mock-provider%2Fmock-provider

# Create pre-relase

Run the [release action](https://github.com/eclipse/kuksa.val.services/actions/workflows/release.yml).

## Check content

Check that content is similar to:

![image](https://github.com/eclipse/kuksa.val.services/assets/30996601/8c7d5aeb-5cd1-4efb-9294-afb4ea87decf)

## Update Release notes

* Generate automated release notes (select previous release as reference)
* Add short summary on top
* Set as "pre-release" and publish

# Contact project manager and ask for approval to publish the release
