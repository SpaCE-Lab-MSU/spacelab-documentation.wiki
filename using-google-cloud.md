## Background

Google Cloud aka GCP is similar to Amazon AWS in that you can pay to use large (or small) computers, clusters and storage.  Google Drive and Docs are part of it, but not the same as storage, and is free for MSU. 


In 2019 Phoebe and Annie applied to the [Google Cloud Research Credits program](https://edu.google.com/programs/credits/research) and we awarded $5000 in credits.  Annie used them for ... 

## 2019 GCP project

### Overview
Our initial use of GCP was to calculate geodiversity over regions surrounding field sites. We have many field sites (>40000 points) for a couple of different taxonomic groups, birds (Breeding Bird Survey) and trees (Forest Inventory and Analysis). At each site, we wanted to calculate the geodiversity within a circle of a given radius (e.g., 1000m, 10000m, 25000m) centered on the site. The ultimate goal of this study, once data are calculated, is to determine how geodiversity influences biodiversity at various scales.

This project was an excellent fit for GCP because the process of extracting rasters over many circles across an entire country or continent can be computationally challenging. This becomes especially difficult with fine or moderate resolution raster data (e.g. Landsat at 30m resolution).

This section briefly outlines our process so far... I only had a chance to get started with creating an instance and getting a basic (and inefficient) script running. There are many improvements that can and should be made in terms of speeding this up and using a less memory.

### Setting up an instance

#### Installing programs on instance

This is a basic list of commands to get everything (Python, GDAL, etc.) installed on a Google Cloud instance. It was written in June 2019 and will get you set up for Python, but R may take more work. All commands are entered in the console.  

_Python and Pip:_  
```
sudo apt-get update   
sudo apt-get install python python-dev python3 python3-dev    
sudo apt-get update    
wget https://bootstrap.pypa.io/get-pip.py    
sudo python get-pip.py    
pip --version    
```

_Virtualenv and Google Cloud Storage:_  
```
sudo pip install --upgrade virtualenv  
virtualenv --python python3 py36  
source py36/bin/activate  
pip install google-cloud-storage  
sudo apt-get update  
deactivate  
```

_GDAL:_  
```
sudo add-apt-repository ppa:ubuntugis/ppa && sudo apt-get update  
sudo apt-get update  
sudo apt-get install gdal-bin  
ogrinfo  
source py36/bin/activate  
sudo apt-get install libgdal-dev  
sudo apt-get install python3-gdal  
gdal-config –version                 #use returned version in place of 2.2.3.3 in the line below   
sudo pip install pygdal==2.2.3.3     #see https://stackoverflow.com/questions/32066828/install-gdal-in-virtualenvwrapper-environment if error (use closest version listed instead)  
```

_Other Python packages:_  
```
pip install numpy  
pip install matplotlib   
pip install pandas  
pip install rasterio  
pip install geopandas  
```

_Mount storage bucket:_  
```
`deactivate`  
`gcloud init`     #follow instructions  
export GCSFUSE_REPO=gcsfuse-`lsb_release -c -s`      
echo "deb http://packages.cloud.google.com/apt $GCSFUSE_REPO main" | sudo tee /etc/apt/sources.list.d/gcsfuse.list  
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -  
sudo apt-get update  
sudo apt-get install gcsfuse  
mkdir /path/to/mount  
gcsfuse example-bucket /path/to/mount  
ls /path/to/mount  
```

_Set up access to bucket:_  
create new account using gcloud init (e.g., plz-service)  
download service account json secret (or copy from bucket folder)  

`gcloud auth activate-service-account --key-file [KEY_FILE]`  

run gcloud init again, linking the new account to the service account authorization  

_Fix GDAL:_  
```
source py36/bin/activate  
gdalinfo --version  
pip install "pygdal==2.4.0.4"      #match pygdal version with gdal version
```  
### Getting geodiversity at point locations

This [Python script](https://github.com/SpACE-plzlab/spacelab-documentation/blob/master/misc/radii_extraction.py) is our initial attempt at the analysis. Note that it is currently not very efficient and uses lots of memory!