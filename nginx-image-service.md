## Install Nginx on MacOS

1. [Install Homebrew](https://brew.sh/) or run `brew update` if you already have it installed
2. Install Nginx with `brew install nginx`

## Setup Nginx on MacOS

Creates directories for Logs and Webroot. Updates the configuration files to have more familiar `sites-enabled` and `sites-available`
**Note: the script will ask for your password to create new directories under /Library and to restart nginx**
1. `git clone https://github.com/eosnetworkfoundation/enf-poap-service`
2. `cd enf-poap-service/scripts`
3. `./generic-nginx-setup.sh` 


## Image Service

Optional: Create virtual environment for python. A virtual environment isolates your environment variables, and prevents changes in this python virtual environment from impacting your every day environment. This is optional because the setup below is unlikely to change your environment variables, and is low risk. Low risk python code doesn't require a virtual environment. 
1. `python3 -m venv venv`
2. `source venv/bin/activate`
 
Install the python package manager. Flask is python web container.
1. Install pip `python3 -m ensurepip`
2. `pip install Flask`
3. `pip install Flask-Uploads`
4. Change the import in `./venv/lib/python3.9/site-packages/flask_uploads.py`
- FROM `from werkzeug import secure_filename, FileStorage`
- TO 
```
from werkzeug.utils import secure_filename
from werkzeug.datastructures import  FileStorage
```

Run the program in the background
1. `python3 ./flask-upload-service.py &`

Test the program
1. Upload `curl -X POST -F photo=/Users/me/Desktop/myphoto.png http://127.0.0.1:3000/image/123.png`
- The uploaded file will be renamed. The filename of the URL is configurable, and the service will write out the image to match file name on the URL. In this case the file name is `123.png`.
- The `/Users/me/Desktop/myphoto.png` is the full path to your local image, on your device
- The extension determine the mime type. The uploaded file and the proved file must have the same extension. In this case the extension is `.png`
- The only supported extensions are png, jpeg, jpg, gif, and svg
2. Retrieve `curl -X GET http://127.0.0.1:3000/image/123.png`
- may use a browser

## Set Nginx to front image service
1. add this to the file `/usr/local/etc/nginx/sites-enabled/image-service.conf`
This will route all requests that come into nginx with path `image/` and send it to our python/Flask image service. Nginx doesn't provide a specific value in this case. Nginx has full HTTP protocol support while Flask does not. When we move into production we will likely change out from Flask to something else, and having Nginx will enables a full and consistent HTTP protocol. 
```
    location /image/ {
      proxy_pass http://127.0.0.1:3000;
    }
```
2. `sudo nginx -s stop`
3. `sudo nginx`

## Exit Python Virtual Env
type this in your shell
1. `deactivate`

## Final Test
1. Upload `curl -X POST -F photo=/Users/me/Desktop/myphote.png http://localhost:8080/image/123.png`
- filename will be same as your file name on URL `123.png` in this case
2. Retrieve `curl -X GET http://localhost:8080/image/123.png`
- may use a browser








