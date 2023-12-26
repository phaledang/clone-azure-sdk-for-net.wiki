PS C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\Python\rest-client> pip install python-dotenv
Collecting python-dotenv
  Downloading python_dotenv-1.0.0-py3-none-any.whl (19 kB)
Installing collected packages: python-dotenv
  WARNING: The script dotenv.exe is installed in 'C:\Users\HP\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.11_qbz5n2kfra8p0\LocalCache\local-packages\Python311\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed python-dotenv-1.0.0

[notice] A new release of pip is available: 23.2.1 -> 23.3.2
[notice] To update, run: C:\Users\HP\AppData\Local\Microsoft\WindowsApps\PythonSoftwareFoundation.Python.3.11_qbz5n2kfra8p0\python.exe -m pip install --upgrade pip
PS C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\Python\rest-client> python rest-client.py
Enter some text ("quit" to stop)
Tên bạn là gì    
{
  "documents": [
    {
      "id": 1,
      "text": "T\u00ean b\u1ea1n l\u00e0 g\u00ec"
    }
  ]
}
{
  "documents": [
    {
      "id": "1",
      "detectedLanguage": {
        "name": "Vietnamese",
        "iso6391Name": "vi",
        "confidenceScore": 1.0
      },
      "warnings": []
    }
  ],
  "errors": [],
  "modelVersion": "2023-12-01"
}

Language: Vietnamese
Enter some text ("quit" to stop)
Good day
{
  "documents": [
    {
      "id": 1,
      "text": "Good day"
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
        "confidenceScore": 0.99
      },
      "warnings": []
    }
  ],
  "errors": [],
  "modelVersion": "2023-12-01"
}

Language: English
Enter some text ("quit" to stop)
quit
PS C:\le\code\ai\clone-ex-mslearn-ai-services\Labfiles\01-use-azure-ai-services\Python\rest-client>