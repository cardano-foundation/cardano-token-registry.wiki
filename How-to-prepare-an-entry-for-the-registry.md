## Pre-Requisites

To register metadata mappings for a native asset on Cardano, you should have some existing knowledge about native assets on Cardano. Start by reading through the [developer guide on Native Assets](https://developers.cardano.org/en/development-environments/native-tokens/native-tokens/).    

After creating a native asset on Cardano you will need the following to proceed with the steps to generate an entry for the registry:     

- The monetary policy script for your native asset.
- The assetName associated with the monetary policy script.
- The policyId of the monetary policy script.
- The private key/s used to define your asset policy.
- Install `cardano-metadata-submitter` (see [cardano-metadata-submitter](https://github.com/input-output-hk/cardano-metadata-submitter)).

## Step 1: Generate the 'subject' for your entry

To create a new entry, you must first obtain your metadata subject. The subject is defined as the concatenation of the base16-encoded policyId and base16-encoded assetName of your asset. In case your assetName is empty, then the policyId is your subject.

For this example, we will consider the following native asset:

`baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f.myassetname`

- Base16 encode your assetName:

```console
$ echo -n "myassetname" | xxd -ps
6d7961737365746e616d65
```
- Concatenate the base16-encoded assetName with the policyId to obtain the 'subject' for your entry: 

`baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65`

## Step 2: Prepare a draft entry

- Initialise a new draft entry for the subject using `cardano-metadata-submitter`

```console
cardano-metadata-submitter --init baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65
```
This creates a draft JSON file named after your subject.

## Step 3: Add required fields 

```console
cardano-metadata-submitter baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65 \
  --name "My Gaming Token" \
  --description "A currency for the Metaverse." \
  --policy policy.json
```
Where `policy.json` is the monetary policy script file that hashes to the policyId.

## Step 4: Add optional fields 

```console
cardano-metadata-submitter baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65 \
  --ticker "TKN" \
  --url "https://finalfantasy.fandom.com/wiki/Gil" \
  --unit "2,cents" \
  --logo "icon.png"
```

## Step 5: Sign your metadata

Each metadata item must be signed with the key/s used to define your asset policy. For this example we assume only a single signing key is required to validate the monetary policy script and that all metadata fields will be signed at once with the signing key file. Please refer to [cardano-metadata-submitter](https://github.com/input-output-hk/cardano-metadata-submitter) for more granular options.

```console
cardano-metadata-submitter baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65 -a policy.skey
```

## Step 6: Finalise your entry

This will run some additional validations on your submission and check that it is considered valid.

```console
cardano-metadata-submitter baa836fef09cb35e180fce4b55ded152907af1e2c840ed5218776f2f6d7961737365746e616d65 --finalize
```
Your finalised metadata file is now ready to submit to the [cardano-token-registry](https://github.com/cardano-foundation/cardano-token-registry). Follow [these steps](/How-to-submit-an-entry-to-the-registry) to proceed with the submission.

