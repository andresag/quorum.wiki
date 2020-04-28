Before drafting a new release of Alastria's quorum own binaries it is common to first merge the changes from JP Morgan latests released version. Here's a simplified guide describing the procedure.

1. Get a copy of Alastria quorum repo

```git clone <alastria/quorum>```

2. From said local copy add a new upstream pointing at JP Morgan's repo

```git remote add upstream <jpmorgan/quoroum>```

3. Pull changes from that upstream into master branch

```git pull upstream master```

4. Solve any merge conflicts that may occur

5. In your local Go development environment compile a new version of geth binaries

```
make geth
[saved in ./build/bin/geth]
```

6. Test the new binary in local/development networks on each type of node: bootnode, validator and regular

7. If test results are positive, draft a new release from alastria/quorum GitHub web

8. Update the tag inside *init.sh*, so that new installed nodes download the new release