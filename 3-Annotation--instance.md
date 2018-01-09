## Annotation  instance 

Original image name =>  instance-annotation-master
### SYSTEM REQUIREMENTS
**MINIMUM:**  
      -OS: Linux (Debian , Ubuntu)   
      -Processor: 2+ Cores  
      -Memory: 8+ GB RAM  
      -Hard Drive: 100+ GB HD space  
      -Other Requirements:  

## What's Included
* **Snpeff / Snpsift**
* **Vep**
  * dbNSFP 
  * dbscSNV
  * MaxEntScan  
  * Plugins 
  * homo_sapiens   
  * homo_sapiens_ref 
* **Gemini** 

## About Tools
This section describes how we install each tools and mention some keynotes, if your want to ssh to the instance and execute annotation process manually. 
 
## 1.Snpeff / Snpsift
Full Document => [official link](http://snpeff.sourceforge.net/index.html)

### 1.1 SnpEff
**1.1.1 Installing SnpEff**
```
# Download latest version
wget http://sourceforge.net/projects/snpeff/files/snpEff_latest_core.zip

# Unzip file
unzip snpEff_latest_core.zip
```
Configuration (snpEff.config)
> Usually you do NOT need to change the configuration. Some peoeple may need to change the location of the databases (data.dirparameter). By default, this parameter points to the data directory where you installed the tool (i.e. in unix systems, this is ./data). If you want to change this, you can edit the snpEff.config file and change the data_dir entry:  

```bash
#---
# Databases are stored here
# E.g.: Information for 'hg19' is stored in data_dir/hg19/
#
# You can use tilde ('~') as first character to refer to your home directory. 
# Also, a non-absolute path will be relative to config's file dir
# 
#---

data.dir = /data/snpeff/
```

**1.1.2 Downloading SnpEff databases**
> By default SnpEff automatically downloads and installs the database for you, so you don't need to do it manually.

You can also see all available databases by running the following command (once SnpEff has been installed):  
```java
java -jar snpEff.jar databases
```

Databases can be downloaded in three different ways:
1. The easiest way is to let SnpEff download and install databases automatically  
2. You can pre-install databases manually using the 'SnpEff download' command (once SnpEff is installed). E.g. to donload the human genome database:  
` java -jar snpEff.jar download GRCh38.76 `
> Note: Current human genome version at the time of writng is GRCh38.76.
3. Manual download: You can browse all available databases here. Make sure the database version matches your SnpEff version (e.g. do not use a 2.1 database with SnpEff 3.0).  

**1.1.3 Usage example** 

```java 
sudo java -Xmx4g -jar snpEff.jar -c snpEff.config -v GRCh38.p7.RefSeq examples/cancer.vcf > examples/cancer.ann.vcf 
```


### 1.2 Snpsift

Full Document => [official link](http://snpeff.sourceforge.net/SnpSift.html)
***

## 2. Vep

Original image name => instance-annotation-master image  
See full documents => [official link](http://www.ensembl.org/info/docs/tools/vep/script/vep_download.html)  
How to interpret result => [consequences](http://www.ensembl.org/info/genome/variation/predicted_data.html#consequences)  

**2.1 Requirements**
```bash
sudo apt-get install zlib1g-dev
sudo apt-get install build-essential
sudo  apt-get install perl-doc
```
VEP requires Perl (>=5.10 recommended) and the DBI and DBD::mysql package installed; see this guide for more information on how to install perl modules.  
```bash
sudo cpan App::cpanminus
sudo  cpan YAML
sudo  cpan install Bundle::DBI
sudo  cpan install DBD::mysql
sudo  cpan install Module::Build
sudo  cpan install Bio::Root::Version
```

**2.2 Installation**  
```bash
sudo perl INSTALL.pl --AUTO acfp --SPECIES homo_sapiens --ASSEMBLY GRCh38 --PLUGINS all --CACHEDIR /data/vep/.vep/
```

Flag  Alternate   Description
```
--AUTO | -a | Run installer without user prompts. Use "a" (API + Bio::DB::HTS/htslib), "l" (Bio::DB::HTS/htslib only), "c" (cache), "f" (FASTA), "p" (plugins) to specify parts to install e.g. -a ac for API and cache
--SPECIES | -s | Comma-separated list of species to install when using --AUTO. To install the RefSeq cache, add "_refseq" to the species name, e.g. "homo_sapiens_refseq", or "_merged" to install the merged Ensembl/RefSeq cache. Remember to use --refseq or --merged when running the VEP with the relevant cache!
--ASSEMBLY | -y | Assembly version to use when using --AUTO. Most species have only one assembly available on each software release; currently this is only required for human on release 76 onwards.
--PLUGINS | -g | Comma-separated list of plugins to install when using --AUTO. To install all available plugins, use "--PLUGINS all". To list available plugins, use "perl INSTALL.pl -a p --PLUGINS list".
--VERSION [version] | -v | By default the script will install the latest version of the Ensembl API (currently 90). Users can force the script to install a different version at their own risk. This flag will also set the data version (cache, FASTA) to install unless set separately with --CACHE_VERSION.
--CACHE_VERSION [version] |   | By default the script will download the latest version of VEP's caches and FASTA files (currently 90). Users can force the script to install a different version at their own risk. Use --VERSION to set the API version separately.
--DESTDIR [dir] | -d | By default the script will install the API modules in a subdirectory of the current directory named "Bio". Using this option users may configure where the Bio directory is created. If something other than the default is used, this directory must either be added to your PERL5LIB environment variable when running the VEP, or included using perl's -I flag:perl -I [dir] vep
--CACHEDIR [dir] | -c | By default the script will install the cache files in the 
```

### 2.3 Install additional resource
Full Document => [official link](https://asia.ensembl.org/info/docs/tools/vep/script/vep_cache.html)  
**Reference file**  
It is also simple to download and set up caches without using the installer. By default, VEP searches for caches in `$HOME/.vep; `to use a different directory when running VEP, use `--dir_cache`.  

```bash
cd $HOME/.vep
curl -O ftp://ftp.ensembl.org/pub/release-91/variation/VEP/homo_sapiens_vep_91_GRCh38.tar.gz
tar xzf homo_sapiens_vep_91_GRCh38.tar.gz
```

**dbNSFP**  
 Note that the 3.x releases of dbNSFP use GRCh38/hg38 coordinates; to use
 this plugin with GRCh37/hg19 data, please download instead one of the 2.9.x
 releases of dbNSFP  
```bash
 wget ftp://dbnsfp:dbnsfp@dbnsfp.softgenetics.com/dbNSFPv3.2a.zip  && \
unzip dbNSFPv3.2a.zip  && \
 head -n1 dbNSFP3.2a_variant.chr1 > h  && \
cat dbNSFP3.2a_variant.chr* | grep -v ^#chr | sort -k1,1 -k2,2n - | cat h - | bgzip -c > dbNSFP.gz  && \
   tabix -s 1 -b 2 -e 2 dbNSFP.gz
```

usage: `--plugin dbNSFP,/path/to/dbNSFP.gz`  
Some tips:  
IF see => Sort Big files,` /tmp/sortA3aLjF: No space left on device`
please use any solution below
```bash
There are several options, but no matter which one(s) you choose, `sort` needs some space to work.
The -T option allows you to specify somewhere else besides /tmp for `sort` to put its stuff.
The -S option may allow you to tell `sort` to use more memory instead of disk space, though it may already use as much as it can finagle.``
The --compress-program option, tells `sort` to compress its temp files using whatever compressor you tell it to use.
Sounds like you want the -T option most of all. Check the man page for more info on these.
```


**dbSscSNV**  
Plugin url: https://raw.githubusercontent.com/Ensembl/VEP_plugins/release/86/dbscSNV.pm  
Available from dbNSFP: `wget ftp://dbnsfp:dbnsfp@dbnsfp.softgenetics.com/dbscSNV.zip`  
Process as follows:  
```bash
unzip dbscSNV.zip && \
head -n1 dbscSNV.chr1 > h && \
cat dbscSNV.chr* | grep -v ^chr | cat h - | bgzip -c > dbscSNV.txt.gz && \
tabix -s 1 -b 2 -e 2 -c c dbscSNV.txt.gz && \
rm dbscSNV.chr*
```
Usage: `--plugin dbscSNV,/path/to/dbscSNV.txt.gz`

**GeneSplicer**  
Plugin url: https://raw.githubusercontent.com/Ensembl/VEP_plugins/release/86/GeneSplicer.pm  
Available from John Hopkins: `wget ftp://ccb.jhu.edu/pub/software/genesplicer/GeneSplicer.tar.gz`  
Unpack to directory  :`tar -xzf   GeneSplicer.tar.gz `  
Usage: `--plugin GeneSplicer,/path/to/genesplicer/bin,/path/to/genesplicer/human,[context=100],[cache_size=50],[tmpdir=/tmp]  `

**MaxEntScan**  
Plugin url: https://raw.githubusercontent.com/Ensembl/VEP_plugins/release/86/MaxEntScan.pm  
available from MIT:` wget -O MaxEntScan.tar.gz http://genes.mit.edu/burgelab/maxent/download/fordownload.tar.gz`   
Unpack to directory :`tar -xzf   MaxEntScan.tar.gz `  
Usage: `--plugin MaxEntScan,/path/to/maxentscan/dir`  

***

## 3. Gemini
See full documents => [Gemini Official](https://gemini.readthedocs.io/en/latest/)  
**0. Pre-request**  
* htslib  
  * liblzma-dev  
  * libbz2-dev 
* VT  

**1. Installation**
```bash
    sudo apt-get install python-dev
    sudo apt-get install zlib1g-dev
    sudo pip install -U pip setuptools
    wget https://raw.github.com/arq5x/gemini/master/gemini/scripts/gemini_install.py
    python gemini_install.py $path_tools $path_data
```
To download optional large files associated with specific analyses in GEMINI, like GERP scores per base pair and CADD scores, pass the --extra flag:
```bash
    gemini update --dataonly --extra cadd_score
    gemini update --dataonly --extra gerp_bp
```


**2. Quick start**  
we now recommend splitting variants with multiple alternates and left-aligning, and trimming all variants before loading into gemini.  

```
#Step 1. split, left-align, and trim variants
vt decompose -s /mnt/speedSeq_data/SR03/SR03.vcf.gz | vt normalize -r /mnt/speedSeq_data/RefGRch37/human_g1k_v37.fasta - > /mnt/speedSeq_data/SR03/SR03.vt.vcf

#Step 2. Annotate with snpEff or VEP (link)
java -Xmx60G -jar  /mnt/speedSeq_data/gemini/extools/snpEff/snpEff/snpEff.jar -c snpEff.config -i vcf -o vcf GRCh37.75 /mnt/speedSeq_data/SR03/SR03.vt.vcf > /mnt/speedSeq_data/SR03/SR03.snpeff.vt.vcf

#Step 3.  Load data to Gemini
 gemini load -v my.vcf -t snpEff --cores 20 my.db
```


**3. GEMINI Workflow**  

As version 0.12.2 of GEMINI it is required that your input VCF file undergo additional preprocessing such that multi-allelic variants are decomposed and normalized using the vt toolset from the Abecasis lab. Note that we have also decomposed and normalized all of the VCF-based annotation files (e.g., ExAC, dbSNP, ClinVar, etc.) so that variants and alleles are properly annotated and we minimize false negative and false positive annotations. For a great discussion of why this is necessary, please read this blog post from Eric Minikel in Daniel MacArthur’s lab.

Essentially, VCF preprocessing for GEMINI now boils down to the following steps
If working with GATK VCFs, you need to correct the AD INFO tag definition to play nicely with vt.
Decompose the original VCF such that variants with multiple alleles are expanded into distinct variant records; one record for each REF/ALT combination.
Normalize the decomposed VCF so that variants are left aligned and represented using the most parsimonious alleles.
Annotate with VEP or snpEff.
bgzip and tabix.  
A workflow for the above steps is given below.  
```bash
#!/bin/bash

# setup
VCF=/path/to/my.vcf
NORMVCF=/path/to/my.norm.vcf.gz
REF=/path/to/human.b37.fasta
SNPEFFJAR=/path/to/snpEff.jar

# decompose, normalize and annotate VCF with snpEff.
# NOTE: can also swap snpEff with VEP
zless $VCF \
   | sed 's/ID=AD,Number=./ID=AD,Number=R/' \
   | vt decompose -s - \
   | vt normalize -r $REF - \
   | java -Xmx4G -jar $SNPEFFJAR GRCh37.75 \
   | bgzip -c > $NORMVCF
tabix -p vcf $NORMVCF

# load the pre-processed VCF into GEMINI
gemini load --cores 3 -t snpEff -v $NORMVCF $db

# query away
gemini query -q "select chrom, start, end, ref, alt, (gts).(*) from variants" \
             --gt-filter "gt_types.mom == HET and \
                          gt_types.dad == HET and \
                          gt_types.kid == HOM_ALT" \
             $db
```

**4.The GEMINI browser interface**  
```
# localhost
gemini browser my.db --use builtin  
# on specific IP and Port 
gemini browser my.db --host $internal-IP --port 8088 [--use puzzle]
```
GEMINI also allows to third_party genome browsers such as **scout** and **puzzle**  
> Don't forget to allow HTTP and port on firewall

***
##    Startup Script 
    #!/bin/bash
    #system
    #sudo gsutil -m cp gs://pilotwgs/Tools/GenomeAnalysisTK-3.8-0.tar.bz2 /data/

    # snpeff 
    # support  GRCh37.75 / GRCh38.86  / GRCh38.p7.RefSeq databases ถ้าจะเล่นกับ versionอื่นต้องโหลดเพิ่มเอง
    sudo gsutil -m cp -r gs://pilotwgs/Tools/snpeff/GRCh37.75/ /data/snpeff/

    # vep 
    #dbNSFP มี สอง file ใช้สำหรับคนละ  Version hg19 => 2_9	/ Grch38 => 3_4
    #sudo mkdir /data/vep/.vep/dbNSFP/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/dbNSFP/2_9hg19/2.9_x/ 	/data/vep/.vep/dbNSFP/

    #dbscSNV
    #sudo mkdir /data/vep/.vep/dbscSNV/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/dbscSNV/* 	/data/vep/.vep/dbscSNV/

    #homo_sapiens   มีสอง Version 90_GRCh38 90_GRCh37
    #sudo mkdir /data/vep/.vep/homo_sapiens/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/homo_sapiens/90_GRCh37/     /data/vep/.vep/homo_sapiens/

    #homo_sapiens_ref (RefSeq transcripts) มีสอง Version 90_GRCh38 90_GRCh37
    #sudo mkdir /data/vep/.vep/homo_sapiens_refseq/`
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/homo_sapiens_refseq/90_GRCh37/ /data/vep/.vep/homo_sapiens_refseq/

    #MaxEntScan  
    #sudo mkdir /data/vep/.vep/MaxEntScan/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/MaxEntScan/ /data/vep/.vep/

    #Plugins 
    #sudo mkdir /data/vep/.vep/Plugins/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/vep/.vep/Plugins/ /data/vep/.vep/
    
    #*********** gemini ***********
    #sudo mkdir /data/gemini/gemini_data/
    sudo gsutil -m cp -r gs://pilotwgs/Tools/gemini/gemini_data/ /data/gemini/

