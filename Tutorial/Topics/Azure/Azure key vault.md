Create key vault service in azure portal.
then go to object secrets and add new object
provide key name and value
go to overview and copy azure key vault uri.

Create manage identity and assign to key vault and app service both.
in code, just using DefaultAzureCredential will automatically fetch the access token.


in program.cs
=====================
// 1. Read the Vault URI from appsettings.json
var keyVaultUrl = builder.Configuration["KeyVault:VaultUri"];

// 2. Connect to Key Vault using DefaultAzureCredential
if (!string.IsNullOrEmpty(keyVaultUrl))
{
    builder.Configuration.AddAzureKeyVault(
        new Uri(keyVaultUrl),
        new DefaultAzureCredential());
}

var app = builder.Build();

// 3. Read the secret just like a normal appsettings value
app.MapGet("/test-secret", (IConfiguration config) =>
{
    var secretValue = config["MyApiKey"];
    return Results.Ok(new { HasSecret = !string.IsNullOrEmpty(secretValue) });
});