# Releasing

## Steps right before a new feature release

1. Update the last release branch (i.e. `v3.41`) with the last fixes applicable to it from the `main` branch
1. On the `main` branch, update the versioning table of the top level README.md to include the new release branch (i.e. `v3.42`)
1. Create a new release branch (i.e. `v3.42`) from the `main` branch, for example:

    ```bash
    git switch -c v3.42 main
    git push -u origin v3.42
    ```

1. Set the `v3` branch to the new release branch (i.e. `v3.42`), for example:

    ```bash
    git branch --force v3 v3.42
    git push --force-with-lease -u origin v3
    ```
