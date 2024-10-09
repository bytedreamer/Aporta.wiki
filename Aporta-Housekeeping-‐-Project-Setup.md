# Aporta Housekeeping - Project Setup

## Startup Project
Set **Aporta** as the startup project. 

![](https://github.com/bytedreamer/Aporta/blob/develop/docs/images/AportaStartupProject.JPG)

## Running the Project

To run the Aporta project, switch from IIS Express to Aporta

![](https://github.com/bytedreamer/Aporta/blob/develop/docs/images/RunningAporta.JPG)

## Configuration
The Aporta Configuration file is located in the **Aporta** Project. 

The configuration file is appsettings.json

![](https://github.com/bytedreamer/Aporta/blob/develop/docs/images/AportaConfig.JPG)

```json
{
    "EventLog": {
        "LogLevel": {
            "Default": "Information", -> configure default logging level
            "Microsoft": "Warning",
            "Microsoft.Hosting.Lifetime": "Information"
            }
    },
    "AllowedHosts": "*",
    "Kestrel": {
        "EndPoints": {
            "Https": {
              "Url": "https://*:8443" -> web site port number (check machine firewall settings if connecting remotely)
            }
        }
    }
}
```





