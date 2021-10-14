In this case, the procedure is the same as for registering new metadata:
- Update your JSON file using token-metadata-creator
- Prior to signing the entry (with the -a | --attest-keyfile option), manually edit the .json.draft file and increment the 'sequenceNumber' for the relevant fields 
- Sign the new entry (will produce new signatures that will replace the existing ones for updated fields)
- Finalize the submission using token-metadata-creator
- Submit a pull request