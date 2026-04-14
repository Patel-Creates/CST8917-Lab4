

## PhotoPipe — Event-Driven Image Processing

PhotoPipe is a serverless image processing pipeline built with Azure Event Grid and Azure Functions.

## Setup
1. Clone the repo and create a `local.settings.json` using `local.settings.example.json` as a template
2. Add your `STORAGE_CONNECTION_STRING` to both local settings and Azure Function App environment variables
3. Deploy the Function App using `func azure functionapp publish <your-app-name>`
4. Open `client.html` in a browser, configure your storage account name, SAS token, and Function App URL to start uploading images

## Youtube Link
https://youtu.be/oG2-KHgJC3s