## CIRI-long

[![Build Status](https://travis-ci.com/Kevinzjy/CIRI-long.svg?token=sq9vq2uzixNezTJhts8Z&branch=master)](https://travis-ci.com/Kevinzjy/CIRI-long)
[![The MIT License](https://img.shields.io/badge/license-MIT-orange.svg)](https://github.com/Kevinzjy/CIRI-long/blob/master/LICENSE)

Circular RNA Identification for Long-Reads Nanopore Sequencing Data

### Author

Authors: Jinyang Zhang(zhangjinyang@biols.ac.cn), Fangqing Zhao(zhfq@biols.ac.cn)

Maintainer: Jinyang Zhang

### Release Notes

- version 0.6.0: Update README 

### License

The code is released under the MIT License. See the `LICENSE` file for more detail

### Installation

#### Dependency

- **`gcc 4.8+` or `clang 3.4+` and `cmake 3.2+` is needed**
- **Only python3 is supported**
- CIRI-long requires pysam lib, which need executable binary and header of zlib, bzip2, xz, 
please refer to documentation of [pysam](https://pysam.readthedocs.io/en/latest/installation.html) for installation instructions
- all python dependencies are listed in `requirements.txt`
- `samtools` version 1.9 or higher
- minimap2

#### Install CIRI-long from source code

Installation under virtualenv is highly recommended. You can simply clone the whole repository, then use `make` to start a complete installation 

```bash
git clone --recursive https://github.com/Kevinzjy/CIRI-long.git CIRI-long
cd CIRI-long

# Create virtual environment
python3 -m venv venv

# Activate virtualenv
source ./venv/bin/activate

# Install CIRI-long
make

# Test for installation
make test
```

The package should take approximately less than 1 min to install on a normal computer.

### Usage

Basic Options

```
usage: CIRI-long [-h] [-v] {call,collapse} ...

positional arguments:
  {call,collapse}  commands

optional arguments:
  -h, --help       show this help message and exit
  -v, --version    show program's version number and exit
```

CIRI-long have two main functions, including (1) candidate circRNAs identification and (2) isoform collapsing. 

#### Step1. circRNA identification

```
usage: CIRI-long call [-h] [-i READS] [-o DIR] [-r REF] [-p PREFIX] [-a GTF] [--canonical] [-t INT] [--debug]

optional arguments:
  -h, --help            show this help message and exit
  -i READS, --in READS  Input reads.fq.gz
  -o DIR, --out DIR     Output directory, default: ./
  -r REF, --ref REF     Reference genome FASTA file
  -p PREFIX, --prefix PREFIX
                        Output sample prefix, (default: CIRI-long)
  -a GTF, --anno GTF    Genome reference gtf
  --canonical           Use canonical splice signal (GT/AG) only, default: True)
  -t INT, --threads INT
                        Number of threads
  --debug               Run in debugging mode, (default: False)
```

NOTE:
- A bwa index for reference genome is required, please use `bwa index` command to generate bwa index before running CIRI-long.

Example usage:

Demo dataset have been included in folder `test_data`, you can use 

```
# Change into testing directory
cd test_data

# Uncompressed test data
gunzip mm10_chr12.fa
gunzip mm10_chr12.gtf
bwa index mm10_chr12.fa mm10_chr12.fa


CIRI-long call -i test_reads.fa \
               -o ./test -r mm10_chr12.fa \
               -p test \
               -a mm10_chr12.gtf \
               -t 8
```

#### Step2. isoform collapse

Basic Options

```
usage: CIRI-long collapse [-h] [-i LIST] [-o DIR] [-p PREFIX] [-r REF] [-a GTF] [--canonical] [-t INT] [--debug]

optional arguments:
  -h, --help            show this help message and exit
  -i LIST, --in LIST    Input list of CIRI-long results
  -o DIR, --out DIR     Output directory, default: ./
  -p PREFIX, --prefix PREFIX
                        Output sample prefix, (default: CIRI-long)
  -r REF, --ref REF     Reference genome FASTA file
  -a GTF, --anno GTF    Genome reference gtf
  --canonical           Use canonical splice signal (GT/AG) only, default: True)
  -t INT, --threads INT
                        Number of threads
  --debug               Run in debugging mode, (default: False)
```

