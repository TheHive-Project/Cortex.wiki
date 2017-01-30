# Cortex analyzers
Analyzers are included in the Cortex binary package but they are in a dedicated GitHub repository [Cortex-Analyzers](https://github.com/CERT-BDF/Cortex-Analyzers). Currently, analyzers are autonomous application, hosted in Cortex server. This will change in future (see our [roadmap](Roadmap)).

## Pre-requisites
Provided analyzers are written in Python. They don't require any build phase but their dependencies must be installed. First install system package dependencies:
```
apt-get install python-pip python2.7-dev ssdeep libfuzzy-dev libfuzzy2 libimage-exiftool-perl
```
Each analyzer comes with its `requirements.txt` file (pip compatible). You can install all requirements with the following commands:
```
cd analyzers
sudo pip install $(cat */requirements.txt | sort -u)
```

## From repository
If you want to get up-to-date analyzers, you can clone the GitHub repository:
```
git clone https://github.com/CERT-BDF/Cortex-Analyzers
```

Don't forget to configure analyzers directory in Cortex configuration:
```
analyzer {
  path = "path/to/analyzers"
}
```
