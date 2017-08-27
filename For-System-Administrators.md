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
1. Clone the repository
```bash
git clone https://github.com/billzt/PrimerServer.git
```
2. **(Important)** Make the directory `save` writable by your HTTP server.

# Configuration

# Test