# Cortex analyzers
Analyzers are included in the Cortex binary package but they are in a dedicated GitHub repository [Cortex-Analyzers](https://github.com/CERT-BDF/Cortex-Analyzers). Currently, analyzers are autonomous application, hosted in Cortex server. This will change in future (see our [road map]()).

## Quick guide
Provided analyzers are written in Python. They don't require any build phase but their dependencies must be installed.

First, clone the repository to get up-to-dated analyzers:
```
cd /opt/cortex
git clone https://github.com/CERT-BDF/Cortex-Analyzers
```

Then install dependencies
```
apt-get install python-pip python2.7-dev ssdeep libfuzzy-dev libfuzzy2 libimage-exiftool-perl
sudo pip install cortexutils datetime simplejson python-magic pefile2 hashlib pydeep pyexifinfo oletools olefile pyeupi
```

## Long guide

### Analyzers installation
Provided analyzers are written in Python. They don't require any build phase but their dependencies must be installed.

First, clone the repository to get up-to-dated analyzers:
```
cd /opt/cortex
git clone https://github.com/CERT-BDF/Cortex-Analyzers
```

### Dependencies of Cortex
First ensure python-pip and its dependencies are installed 
```
apt-get install python-pip python2.7-dev
```
Analyzers use a base library `cortexutils` which to common tasks (get configuration parameters, parse inputs, format outputs, ...)
```
sudo pip install cortexutils
```
Then you must install dependencies of each analyzers

#### DNSDB

```
sudo pip install datetime simplejson
```
#### Domaintools

#### File_Info

install pehashng: 
```
git clone https://github.com/AnyMaster/pehashng
cd pehashng
sudo python setup.py install
```
and other dependencies:
```
sudo apt-get install ssdeep libfuzzy-dev libfuzzy2 libimage-exiftool-perl
sudo pip install python-magic pefile2 hashlib pydeep pyexifinfo oletools olefile
```

#### PhishingInitiativeLookup

```
sudo pip install pyeupi
```