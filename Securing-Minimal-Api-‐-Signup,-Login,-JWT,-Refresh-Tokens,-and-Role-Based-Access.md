https://medium.com/codex/securing-the-net-9-app-signup-login-jwt-refresh-tokens-and-role-based-access-with-postgresql-43df24fd0ba2


### ADD PACKAGEs
A package need to work with the ef migrations
dotnet add package Microsoft.EntityFrameworkCore.Design

Packages for the identity
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore

A package to generate the jwt tokens
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer


### Create a new folder named Models. 
Then create a new class namedApplicationUser in the Models folder.

    // Models/ApplicationUser.cs
    public class ApplicationUser : IdentityUser
    {
        public string Name { get; set; } = string.Empty;
    }





## ERROR: 
"Unable to find the required services. Please add all the required services by calling 'IServiceCollection.AddAuthorization'" --> **builder.Services.AddAuthorization()**