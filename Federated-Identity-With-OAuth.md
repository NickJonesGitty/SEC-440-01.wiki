## Pre-Lab

- Create an OAuth “test” app on Github

- Configure a Flask webapp on xubuntu-wan that uses the Github OAuth “Test” app

- Monitor the OAuth process using Firefox Developer mode

- Create an OAuth “prod” app on Github

- Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app


### Create an OAuth Application in Github

- **GitHub -> Settings  ->Developer Settings**

**Application Name:** _<whatever-you-want>_

**Homepage URL:** _https://127.0.0.1:5000_

**Auth Callback URL:** _https://127.0.0.1:5000/callback_

- This will generate a **client ID** _(public)_, and a **client Secret** _(private)_

**Register the application.**

**SAVE the Client ID and Client Secret in a secure location**

The OAuth Application is configured.