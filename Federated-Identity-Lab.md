# OAuth Settings in GitHub
Before deploying any applications to AWS, I had to run the application locally. In GitHub, I went to Settings -> Developer Settings. I clicked on OAuth Apps and was able to create one with the following settings:
* Name: OAuth-Test-SEC-440-KK
* Homepage URL: https://127.0.0.1:5000
* Description: Test OAuth App for SEC-440
* Authorization callback URL: https://127.0.0.1:5000/callback

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/c64a3808-71c7-4487-9f93-e6ec1bce4364)

Then I logged into my xubuntu-wan and grabbed the client secret from GitHub by clicking "Generate a new client secret". I copied it into a file called `github.key`, which I put on my Desktop.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/b39bafd6-d307-4555-a824-26581face15e)

# Setting up the Test Environment
To set up Flask, I had to start by installing the necessary packages:
```
sudo apt update
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
sudo apt install python3.10-venv
```
Then I used pip to install the python package virtualenv:
```
pip3 install virtualenvwrapper
```
Once that was good, I created a folder for my OAuth app called `oauthlab` and created a creds.json file:
```
mkdir oauthlab
cd oauthlab
sudo nano creds.json
```
I pasted the following into the json file:
```
{
    "client_id":"id",
    "client_secret":"secret",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/63fc73ba-c132-43c2-8240-7e03a7e3b828)

Following that, I created file called `webapp.py` (also located in the `oauthlab` folder) and copied some [Flask Web App Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) to it. I also included the following customizations:
* Have it “import json”
* Have it read in creds.json
* Change variables to use values from json file
* Change last block to use SSL

