**secret.json** file is saved on each developer’s machine locally in the special folder assigned to the project the folder name is a GUID specific for a project, depending on your OS:

* Windows: %APPDATA%\microsoft\UserSecrets\<userSecretsId>\secrets.json
* Linux: ~/.microsoft/usersecrets/<userSecretsId>/secrets.json
* Mac: ~/.microsoft/usersecrets/<userSecretsId>/secrets.json

The <userSecretsId> is basically a GUID which can be checked in the .csproj file.


