# Updating existing metadata json files
Basically for updating metadata entries in the token registry the process is the same as for adding a new metadata entry like described [here](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29) with only some slight differences. If you still have a _draft file_ available from a previous metadata creation session you start with step 2.

1. Start from scratch with a new JSON file using token-metadata-creator ([steps 1 - 4 of the preparation process](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29))
2. If you still have the raw JSON file (the one that hasn't been signed and finalized ending with .json.draft), edit the values that need to change manually or use token-metadata-creator to do so.
3. Prior to signing the entry, manually edit the .json.draft file and increment the 'sequenceNumber' for the relevant fields. It is important that the sequenceNumber is incremented and that it is incremented before the signing is done because the signature includes this sequenceNumber.
4. Sign the new entry (will produce new signatures that will replace the existing ones for updated fields) ([Step 5](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29)).
5. Finalize the submission using token-metadata-creator ([Step 6](https://github.com/cardano-foundation/cardano-token-registry/wiki/How-to-prepare-an-entry-for-the-registry-%28NA-policy-script%29))
6. Submit a new pull request

## Example 1 starting from scratch
We want to update the `description` property of the following metadata file that has already been registered.
```json
{}
```

### Step 1: Create a new draft file with the same 
```console
token-metadata-creator entry --init baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65
```
### Step 2: Add the properties including the updated value for the `description` property: 
```console
token-metadata-creator entry baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65 \
  --name "My updated Gaming Token name" \
  --description "My updated description." \
  --policy policy.json \
  --ticker "TKN" \
  --url "https://finalfantasy.fandom.com/wiki/Gil" \
  --logo "icon.png" \
  --decimals 4  
```
### REMARK: If you still have the draft file available from the previous metadata creation process, open an editor, edit the property values manually and continue with step 3.

### Step 3: Edit `sequenceNumber``
Open a file editor and increment the `sequenceNumber` field of each property that has been updated. This results in the following draft file:
```json
{}
```
###

### Step 3: Sign and finalize the metadata file.
* Sign the file via
```console
token-metadata-creator entry baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65 -a policy.skey
````

* Finalize the file via
```console
token-metadata-creator entry baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65 --finalize
```

The finalized file looks like:
```json
{}
```

### Step 4 PR
Follow the instructions provided [here](How-to-submit-an-entry-to-the-registry).