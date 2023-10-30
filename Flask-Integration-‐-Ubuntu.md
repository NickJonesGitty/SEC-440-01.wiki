## Flask Configuration & Implementation

**Install the necessary packages:**

```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.10-venv
pip3 install virtualenvwrapper
```

Copy the Flask App source code into a file -> webapp.py

[Flask Source Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example)

Make a creds.json file with the following contents:

```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```

Add the following lines to webapp.py to read creds.json: 

```
fileObject = open("creds.json", "r")
jsoncontent = fileObject.read()
creds = json.loads(jsoncontent) 
```

Change variables to use values from json file. 

Change last block to use SSL by adding this line:

```
    if __name__ == "__main__":
  
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"
    app.secret_key = os.urandom(24)
    # app.run(debug=True)
    app.run(ssl_context="adhoc")
```

Create the virtual environment and install dependencies with the following commands:
python3 -m venv venv
source venv/bin/activate
