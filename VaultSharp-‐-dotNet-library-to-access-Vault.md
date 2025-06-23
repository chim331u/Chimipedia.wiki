[Refer To Project Docs](https://www.nuget.org/packages/VaultSharp)

# Snippets

## Username and Password Auth Method
    IAuthMethodInfo authMethod = new UserPassAuthMethodInfo(username, password);
    var vaultClientSettings = new VaultClientSettings("https://MY_VAULT_SERVER:8200", authMethod);
    
    IVaultClient vaultClient = new VaultClient(vaultClientSettings);
    
    // any operations done using the vaultClient will use the vault token/policies mapped to the username/password.`

### Get Token:

    ...
    var userPassAuthInfo = new UserPassAuthInfo
    {
        Username = username,
        Password = password
    };

    try
        {
            var response = await vaultClient.V1.Auth.UserPass.LoginAsync(userPassAuthInfo);
            return response.AuthInfo.ClientToken;
        {
            catch (Exception ex)
        {
            // Handle authentication errors
            Console.WriteLine($"Authentication failed: {ex.Message}");
            return null;
        {
    ...


## Key Value Secrets Engine - V1
### Create/Update Secret
This endpoint stores/update a secret at the specified location and REPLACE the PATH
If the **value does not yet exist**, the calling token must have an ACL policy granting the **create **capability.
If the **value already exists**, the calling token must have an ACL policy granting the **update **capability.

    var value = new Dictionary<string, object> { { "key1", "val1" }, { "key2", 2 } };
    var writtenValue = await vaultClient.V1.Secrets.KeyValue.V1.WriteSecretAsync(secretPath, value);
    var writtenValue = await vaultClient.V1.Secrets.KeyValue.V2.WriteSecretAsync(secretPath, value, checkAndSet);

### Path Secret
This endpoint stores/update a secret at the specified location WITHOUT replace the path (Add/Update only the specific Key/value)
    var value = new Dictionary<string, object> { { "key1", "val1" }, { "key2", 2 } };
    var patchedValue = await vaultClient.V1.Secrets.KeyValue.V1.WriteSecretAsync(secretPath, value);
    var patchedValue = await vaultClient.V1.Secrets.KeyValue.V2.PatchSecretAsync(secretPath, value, checkAndSet);


### Read Secret
Reads the secret at the specified location returning data.
    //// Use client to read a v1 key-value secret.
    //Secret<Dictionary<string, object>> kv1Secret = await vaultClient.V1.Secrets.KeyValue.V1.ReadSecretAsync("v1-secret-name");
    //Dictionary<string, object> dataDictionary = kv1Secret.Data;

    // Use client to read a v2 key-value secret.
    // Very important to provide mountpath and secret name as two separate parameters. Don't provide a single combined string.`
    // Please use named parameters for 100% clarity of code. (the method also takes version and wrapTimeToLive as params)`
    Secret<Dictionary<string, object>> kv2Secret = await vaultClient.V1.Secrets.KeyValue.V2.ReadSecretAsync(path: "v2-secret-name", mountPoint: mountPointIfNotDefault");
    Dictionary<string, object> dataDictionary = kv2Secret.Data;

### List Secrets
This endpoint returns a list of key names at the specified location.
Folders are suffixed with /. The input must be a folder; list on a file will not return a value.
Note that no policy-based filtering is performed on keys; do not encode sensitive information in key names.
The values themselves are not accessible via this command.

    Secret<ListInfo> secret = await vaultClient.V1.Secrets.KeyValue.V1.ReadSecretPathsAsync(path);
    Secret<ListInfo> secret = await vaultClient.V1.Secrets.KeyValue.V2.ReadSecretPathsAsync(path);
    ListInfo paths = secret.Data;

### Delete Secret
This endpoint deletes the secret at the specified location.

    await vaultClient.V1.Secrets.KeyValue.V1.DeleteSecretAsync(secretPath);

### Destroy Secret
This endpoint destroys the secret at the specified location for the given versions.
    await vaultClient.V1.Secrets.KeyValue.V2.DestroySecretAsync(secretPath, new List<int> { 1, 2 });

## Encrypt/Decrypt Methods

### Encrypt Method - Encrypt Single Item
    var encryptOptions = new EncryptRequestOptions
    {
        BatchedEncryptionItems = new List<EncryptionItem>
        {
        new EncryptionItem { Base64EncodedContext = encodedContext1, Base64EncodedPlainText = encodedPlainText1 },
        new EncryptionItem { Base64EncodedContext = encodedContext2, Base64EncodedPlainText = encodedPlainText2 },
        new EncryptionItem { Base64EncodedContext = encodedContext3, Base64EncodedPlainText = encodedPlainText3 },
        }
    };

    Secret<EncryptionResponse> encryptionResponse = await _authenticatedVaultClient.V1.Secrets.Transit.EncryptAsync(keyName, encryptOptions);
    string firstCipherText = encryptionResponse.Data.BatchedResults.First().CipherText;

### Decrypt Method - Decrypt Single Item

var decryptOptions = new DecryptRequestOptions
    {
    CipherText = cipherText,
    Base64EncodedContext = encodedContext,
    };

    Secret<DecryptionResponse> decryptionResponse = await _authenticatedVaultClient.V1.Secrets.Transit.DecryptAsync(keyName, decryptOptions);
    string encodedPlainText = decryptionResponse.Data.Base64EncodedPlainText;