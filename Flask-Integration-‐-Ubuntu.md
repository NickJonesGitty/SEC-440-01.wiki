## Flask Configuration & Implementation

_i._ **Install the necessary packages:**

```apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev```

```apt install python3.10-venv```

```pip3 install virtualenvwrapper```


_ii._ **Copy the Flask App source code into a file** _-> webapp.py_

[Flask Source Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example)

_iii._ Make a _creds.json_ file with the **following contents**:

```
{
    "client_id":"potato",
    "client_secret":"carrot",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```

_iv._ **Add the following lines** to _webapp.py_ 

**We need to instruct the Application to read creds.json:**

```
fileObject = open("creds.json", "r")
jsoncontent = fileObject.read()
creds = json.loads(jsoncontent) 
```

_v._ **Change variables to use values from json file.**

_vi._ Go the the end of the webapp.py file:

```
    if __name__ == "__main__":
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"
    app.secret_key = os.urandom(24)
    # app.run(debug=True)
    app.run(ssl_context="adhoc")
```

**Create the virtual environment and install dependencies with the following commands:**

```python3 -m venv venv```

```source venv/bin/activate```
