# Updating existing metadata json files
Basically for updating metadata entries in the token registry the process is the same as for adding a new metadata entry like described [here](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29) with only some slight differences. If you still have a _draft file_ available from a previous metadata creation session you start with step 2.

1. Start from scratch with a new JSON file using token-metadata-creator ([steps 1 - 4 of the preparation process](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29))
2. If you still have the raw JSON file (the one that hasn't been signed and finalized ending with .json.draft), edit the values that need to change manually or use token-metadata-creator to do so.
3. Prior to signing the entry, manually edit the .json.draft file and increment the 'sequenceNumber' for the relevant fields. It is important that the sequenceNumber is incremented and that it is incremented before the signing is done because the signature includes this sequenceNumber.
4. Sign the new entry (will produce new signatures that will replace the existing ones for updated fields) ([Step 5](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29)).
5. Finalize the submission using token-metadata-creator ([Step 6](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29))
6. Submit a new pull request

## Example 1 starting from scratch
## Example 2 starting with an existing draft file