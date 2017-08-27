# Requirements
## Environment
* OS: Linux
* Environment: Perl (>=5.10), PHP (>=5.3) together with HTTP service
## Software
* [Primer3](https://sourceforge.net/projects/primer3/) (>=2.3). 
> Please set up Primer3 carefully to make sure it works properly, especially the [PRIMER_THERMODYNAMIC_PARAMETERS_PATH](http://primer3.ut.ee/primer3web_help.htm#PRIMER_THERMODYNAMIC_PARAMETERS_PATH)
* [Samtools](http://www.htslib.org/) (>=1.2).
* [NCBI BLAST+](https://blast.ncbi.nlm.nih.gov/Blast.cgi) (>=2.2.18)
> It must be BLAST+, not the legacy BLAST
 
# Installation
1. Clone the repository to a location where your HTTP server can visit
```bash
$ cd /var/www/html/
$ git clone https://github.com/billzt/PrimerServer.git
```
2. **(Important)** Make the directory `save` writable by your HTTP server. For example, if you are using **Apache HTTP server on CentOS system**, you might try:
```bash
$ cd PrimerServer
$ sudo chgrp apache save
$ sudo chmod 775 save
```
> For other HTTP server (such as Nigix) or other Linux distribution (such as Ubuntu), please refer to their documents
3. Copy the configuration file as **`config.ini`** and do some necessary configuration (see below).
```bash
$ cp config.sample.ini config.ini
```
4. Visit on your web browser as: http://your.domain/PrimerServer

# Configuration
## Mandatory
* Software Path (Absolute):
```bash
samtools = "/path/to/samtools"
primer3 = "/path/to/primer3_core"
blastn = "/path/to/blastn"
makeblastdb = "/path/to/makeblastdb"
```
* NCBI BLAST Database Directory (Absolute):
```bash
database = "/path/to/db"
```
## Recommend
* System Configuration
```bash
useCPU = 20
```
> The number of CPUs used by PrimerServer. Suggesting to set it as many as possible, as this would strongly affect the running time.


```bash
showInfo = false
```
> Whether to show detailed inforamtion of your server on the web UI. If you are deploying a product app, please turn it to false.
![]( https://raw.githubusercontent.com/billzt/figure/master/PrimerServer-showInfo-false.png) <br/>
If you are deploying a developing or intranet app, you can turn it to true.
![]( https://raw.githubusercontent.com/billzt/figure/master/PrimerServer-showInfo-true.png)

```bash
removeTmp = true
```
> Whether to delete the tempory files after users closing the window. If you want to debug, please turn it to false.

## Optional

# Test

# Database Preparation
