## Background

Google Cloud aka GCP is similar to Amazon AWS in that you can pay to use large (or small) computers, clusters and storage.  Google Drive and Docs are part of it, but not the same as storage, and is free for MSU. 


In 2019 Phoebe and Annie applied to the [Google Cloud Research Credits program](https://edu.google.com/programs/credits/research) and we awarded $5000 in credits.  Annie used them for ... 

## 2019 GCP project

### Setting up an instance

#### Installing programs on instance

This is a basic list of commands to get everything (Python, GDAL, etc.) installed on a Google Cloud instance. It was written in June 2019 and will get you set up for Python, but R may take more work. All commands are entered in the console.  

_Python and Pip:_  
`sudo apt-get update`  
`sudo apt-get install python python-dev python3 python3-dev`  
`sudo apt-get update`  
`wget https://bootstrap.pypa.io/get-pip.py`  
`sudo python get-pip.py`  
`pip --version`  

_Virtualenv and Google Cloud Storage:_  
`__sudo pip install --upgrade virtualenv__`  
`__virtualenv --python python3 py36__`  
`__source py36/bin/activate__`  
`__pip install google-cloud-storage__`  
`__sudo apt-get update__`  
`__deactivate__`  

_GDAL:_  
`sudo add-apt-repository ppa:ubuntugis/ppa && sudo apt-get update`  
`sudo apt-get update`  
`sudo apt-get install gdal-bin`  
`ogrinfo`  
`source py36/bin/activate`  
`sudo apt-get install libgdal-dev`  
`sudo apt-get install python3-gdal`  
`gdal-config –version # use returned version in place of 2.2.3.3 below`  
`sudo pip install pygdal==2.2.3.3` _(see https://stackoverflow.com/questions/32066828/install-gdal-in-  virtualenvwrapper-environment if error (use closest version listed instead)) _  

_Other Python packages:_  
`pip install numpy`  
`pip install matplotlib`  
`pip install pandas`  
`pip install rasterio`  
`pip install geopandas`  

_Mount storage bucket:_  
`deactivate`  
`gcloud init` _(follow instructions here)_  
`export GCSFUSE_REPO=gcsfuse-`lsb_release -c -s``  
`echo "deb http://packages.cloud.google.com/apt $GCSFUSE_REPO main" | sudo tee   /etc/apt/sources.list.d/gcsfuse.list`  
`curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -`  
`sudo apt-get update`  
`sudo apt-get install gcsfuse`  
`mkdir /path/to/mount`  
`gcsfuse example-bucket /path/to/mount`  
`ls /path/to/mount`  

_Set up access to bucket:_  
create new account using gcloud init (e.g., plz-service)  
download service account json secret (or copy from bucket folder)  

`gcloud auth activate-service-account --key-file [KEY_FILE]`  

run gcloud init again, linking the new account to the service account authorization  

_Fix GDAL:_  
`source py36/bin/activate`  
`gdalinfo --version`  
`pip install "pygdal==2.4.0.4"` _(match pygdal version with gdal version)_  
