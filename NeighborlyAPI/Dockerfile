# Use official Azure Functions Python base image
FROM mcr.microsoft.com/azure-functions/python:4-python3.11

# Copy function app files
COPY . /home/site/wwwroot

# Install dependencies
RUN pip install --upgrade pip
RUN pip install -r /home/site/wwwroot/requirements.txt

# Expose port
ENV AzureWebJobsScriptRoot=/home/site/wwwroot \
    AzureFunctionsJobHost__Logging__Console__IsEnabled=true
