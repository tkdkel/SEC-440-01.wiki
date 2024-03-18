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

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/c875bc0a-52e7-40c9-a33b-1418da39d429)
![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/bb4d236e-ae9e-475d-923a-32e3e0bd4314)
![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/103c2e3a-bf15-4788-946e-99bd7d7c9ffb)
![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/42871317-a201-489b-a809-78a144b64ff2)

Then I created a virtual environment and sourced it:
```
python3 -m venv venv
source venv/bin/activate
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/e5ae296c-33c1-4586-a000-8c891c92aefb)

I also installed the other requirements:
```
pip3 install wheel
pip3 install Flask
pip3 install pyOpenSSL
pip3 install requests_oauthlib
```
After that, I was able to run the Python app:
```
python3 webapp.py
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/2934a6b2-a606-4063-8b56-292f878bc255)

I went to the URL it gave me (https://127.0.0.1:5000), which gave me an authorization screen:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/6cb3be25-abb2-4ef3-9cb8-2cb524049ac3)

Once I authorized the app, I was able to see the data on my profile:

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/db68ec80-d85b-4c66-8cec-a4256494a3c4)

# Creating the OAuth “Prod App” for AWS
After the app was authorized, I created a new Ubuntu 22.04 LTS instance on AWS via the AWS Academy Learner Lab. I also set the security group to allow tcp/5000 through.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/728d668c-6260-4bdc-b2b0-e9c457e6e1fb)
![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/dab74e58-e8e6-4034-b519-e631f2290756)

Then I created a new Github OAuth App called Prod to use on the EC2 server, following the same steps as I did the first time.

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/9f547037-9a08-454b-a0c3-e0cb9eaa8e46)
 
>NOTE: The Homepage URL and callback URL are the public IPv4 address of the EC2 instance

On xubuntu-wan, I downloaded the keypair I created and used it to SSH into the EC2 instance:
```
chmod 400 fedidentity.pem
ssh -i fedidentity.pem ubuntu@ec2-3-82-60-228.compute-1.amazonaws.com
```

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/8876c91a-f38f-499a-b416-5175d47275fd)

I made a second webapp.py file on the AWS server called `webapp2.py`, which was edited to add the following line to the end:
```
app.run(host=”0.0.0.0”, port=”5000”,ssl_context="adhoc")
```
I also downloaded the requirements (like in the first step) and created a `creds.json` file. Then I set up the environment and ran it:
```
python3 -m venv venv
source venv/bin/activate
pip3 install wheel Flask pyOpenSSL request_oauthlib
python3 webapp.py
```
> NOTE: I almost cried trying to get this to connect then it magically connected. Cool

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/40dcd30c-fd4d-4016-ac59-57136f014e5e)

![image](https://github.com/tkdkel/SEC-440-01/assets/71239751/67365b2c-ddda-4b24-9507-b74f73f97383)

# Reflection
This lab was interesting, but very tedious for me. I'm not very good with repeating things cause I start to lose focus, so it took me longer than it probably should have. There was also a point where I couldn't connect to the EC2 public DNS, which was probably due to a slow connection. It decided to connect after me sitting there for 10 minutes. Aside from that, it was pretty straight-forward and I enjoyed working GitHub into AWS and our VMs. 