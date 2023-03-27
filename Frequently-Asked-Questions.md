#### Q: Where does KeeShepherd store my secrets?

**A: KeeShepherd does not**. 

The actual secret values remain where they belong (Azure Key Vault secrets - in Azure Key Vault, Azure resource-specific credentials and connection strings - in their respective Azure resources, GitHub secrets - in GitHub etc.) and are only taken from there **on-demand**, e.g. when doing the `Unstash` operation or when you execute the `Copy Value to Clipboard` command. 

For some secret types (e.g. Azure DevOps PATs) there is no way to retrieve its value once it was created. When creating such a secret through KeeShepherd, you will be asked to choose some other, secure place to store it, e.g. Azure Key Vault.

In its Metadata Storage KeeShepherd only stores the following:
* Cryptographically strong salted SHA256 hashes of your secrets. Salt is stored separately (either in VsCode SecretStorage or in Azure Key Vault - it's up to you to decide).
* **Links** to your secrets (e.g. for an Azure Key Vault secret it would be a URL like `https://my-vault.vault.azure.net/secrets/my-secret`).
* Lengths of your secrets.
* Local paths to files where your Supervised/Managed secrets are placed in.
* Secret-specific metadata, e.g. creation/modification timestamps, secret type, PAT scopes etc.

You can choose where to store Metadata Storage. Current options are:
* Locally, in form of JSON files (in `C:\Users\my-login\AppData\Roaming\Code\User\globalStorage\kee-shepherd.kee-shepherd-vscode` on Windows) - more secure, yet not shareable across machines.
* In a dedicated Azure Table - shareable across machines/team members, yet it's then your job to control who has access to that table.


#### Q: What random generator KeeShepherd uses to generate secrets?

**A: [Libsodium's randombytes_uniform()](https://libsodium.gitbook.io/doc/generating_random_data#usage).**

   [Code is here](https://github.com/scale-tone/kee-shepherd/blob/main/kee-shepherd-vscode/src/tree-views/TreeViewBase.ts#L73).
