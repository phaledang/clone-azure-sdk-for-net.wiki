PS C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\C-Sharp\rest-client> dotnet run                                              
You must install or update .NET to run this application.

App: C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\C-Sharp\rest-client\bin\Debug\net7.0\rest_client.exe
Architecture: x64
Framework: 'Microsoft.NETCore.App', version '7.0.0' (x64)
.NET location: C:\Program Files\dotnet

The following frameworks were found:
  8.0.0 at [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]

Learn more:
https://aka.ms/dotnet/app-launch-failed

To install missing framework, download:
https://aka.ms/dotnet-core-applaunch?framework=Microsoft.NETCore.App&framework_version=7.0.0&arch=x64&rid=win-x64&os=win10
PS C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\C-Sharp\rest-client> dotnet run                                                                               
You must install or update .NET to run this application.

App: C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\C-Sharp\rest-client\bin\Debug\net7.0\rest_client.exe
Architecture: x64
Framework: 'Microsoft.NETCore.App', version '7.0.0' (x64)
.NET location: C:\Program Files\dotnet

The following frameworks were found:
  8.0.0 at [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]

Learn more:
https://aka.ms/dotnet/app-launch-failed

To install missing framework, download:
https://aka.ms/dotnet-core-applaunch?framework=Microsoft.NETCore.App&framework_version=7.0.0&arch=x64&rid=win-x64&os=win10
PS C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\C-Sharp\rest-client> dotnet run
Enter some text ('quit' to stop)
abc
{
  "documents": [
    {
      "id": 1,
      "text": "abc"
    }
  ]
}
{
  "documents": [
    {
      "id": "1",
      "detectedLanguage": {
        "name": "English",
        "iso6391Name": "en",
        "confidenceScore": 0.28
      },
      "warnings": []
    }
  ],
  "errors": [],
  "modelVersion": "2023-12-01"
}

Language: English
Enter some text ('quit' to stop)
xyz
{
  "documents": [
    {
      "id": 1,
      "text": "xyz"
    }
  ]
}
{
  "documents": [
    {
      "id": "1",
      "detectedLanguage": {
        "name": "Chinese_Traditional",
        "iso6391Name": "zh_cht",
        "confidenceScore": 0.38
      },
      "warnings": []
    }
  ],
  "errors": [],
  "modelVersion": "2023-12-01"
}

Language: Chinese_Traditional
Enter some text ('quit' to stop)
