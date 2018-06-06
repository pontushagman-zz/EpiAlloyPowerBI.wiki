# Dokumentasjon
Eksempelkode med rapport implementert som en blokk i Alloy (demo site) kan lastes ned her:
https://github.com/pontushagman/EpiAlloyPowerBI

Blokken er laget med følgende filer:
Models/Blocks/PowerBIBlock.cs
Controllers/PowerBIBlockController.cs
Views/PowerBIBlock/Index.cshtml
EpiAlloyPowerBI/Business/PowerBI/EmbedToken
Static/gfx/PowerBI_Logo.png
Nuget-pakker som denne løsning bygger på:
Microsoft.PowerBI.JavaScript 
Microsoft.IdentityModel.Clients.ActiveDirectory
RestSharp
(Trenger altså ikke pakken Microsoft.PowerBI.Api med avhengighet mot Newtonsoft.Json)

AppSettings i web.config => 
    <add key="clientId" value="byttes ut med deres guid" />
    <add key="groupId" value="byttes ut med deres guid " />
    <add key="reportId" value="byttes ut med deres guid " />
    <add key="pbiUsername" value="byttes ut med deres  login/(email)" />
    <add key="pbiPassword" value="byttes ut med deres passord*" />
    <add key="authorityUrl" value="https://login.microsoftonline.com/common/oauth2/authorize" />
    <add key="resourceUrl" value="https://analysis.windows.net/powerbi/api" />
    <add key="apiUrl" value="https://api.powerbi.com" />
    <add key="embedUrlBase" value="https://app.powerbi.com" />