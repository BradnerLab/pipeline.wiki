## Motif Liquidator: High Performance DNA Motif Analysis

From the team that produced [bamliquidator](https://github.com/BradnerLab/pipeline/wiki/bamliquidator):

![](https://github.com/BradnerLab/pipeline/wiki/Fast.png)

* Up to 93x faster than [MEME FIMO](http://meme-suite.org/doc/fimo.html)
    * uses same [MEME motif format](http://meme-suite.org/doc/meme-format.html)
    * motif_liquidator and FIMO results are identical
* Multithreaded and optimized C++ to scale on modern hardware
* Supports DNA sequences in FASTA file format, with beta support for the BAM file format
* Permissive/free licensing with [MIT License](https://opensource.org/licenses/MIT)

## Quick Start

### 1. Download

Download one of the following binaries:
* RedHat/CentOS: [liquidator_centos_6_8_latest.tar.gz](https://www.dropbox.com/s/xht3hhikggy5sbj/liquidator_centos_6_8_latest.tar.gz)
* Ubuntu 16.04 Xenial [liquidator_ubuntu_16_04_latest.tar.gz](https://www.dropbox.com/s/u3ykqnj48cyyytk/liquidator_ubuntu_16_04_latest.tar.gz)
* Ubuntu 14.04 Trusty [liquidator_ubuntu_14_04_latest.tar.gz](https://www.dropbox.com/s/czaw1vac3qtvrf4/liquidator_ubuntu_14_04_latest.tar.gz)

If you aren't sure which to download, check `cat /etc/issue`. If you have any problems getting started (e.g. need additional binaries, unit tests fail, etc.), please email John DiMatteo at jdimatteo@boulderlabs.com.

This wiki will be updated with links to newer binaries as they become available.

### 2. Verify Tests Pass

For example:

```
$ wget https://www.dropbox.com/s/czaw1vac3qtvrf4/liquidator_ubuntu_14_04_latest.tar.gz
$ tar -xzf liquidator_ubuntu_14_04_latest.tar.gz
$ cd liquidator_ubuntu_14_04_latest
liquidator_ubuntu_14_04_latest$ source source_this_from_this_directory.sh
liquidator_ubuntu_14_04_latest$ ./cpp_test
...
[  PASSED  ] 9 tests
```

Verify the last line of cpp_test says "PASSED".

### 3. Run motif_liquidator

For example:

```
$ wget https://www.dropbox.com/s/83gi7y5c2yzbsoz/04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta
$ wget https://www.dropbox.com/sh/342j6x5cx2r1vr8/AADLE4g39BOcjCkhQWQPquzHa/HOCOMOCOv9_AHR_si.meme
$ motif_liquidator HOCOMOCOv9_AHR_si.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator.out
```

Note that if you don't otherwise have the prerequisite shared libraries installed, you will need to `source source_this_from_this_directory.sh` as shown in the "Verify Tests Pass" section.

## Comparison to FIMO

In all testing to date, motif_liquidator produces exactly the same results as FIMO, just faster and in different line orders.

For example, following example shows motif_liquidator producing exact same results 93x faster:

```
$ wget https://www.dropbox.com/s/83gi7y5c2yzbsoz/04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta
$ wget https://www.dropbox.com/sh/342j6x5cx2r1vr8/AADLE4g39BOcjCkhQWQPquzHa/HOCOMOCOv9_AHR_si.meme
$ time motif_liquidator HOCOMOCOv9_AHR_si.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator_HOCOMOCOv9_AHR_si.out

real    0m0.355s
user    0m5.108s
sys     0m0.208s

$ time fimo --motif AHR_si -verbosity 1 -text -oc FIMO HOCOMOCOv9_AHR_si.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta > fimo_HOCOMOCOv9_AHR_si.out
Warning: text mode turns off computation of q-values

real    0m33.340s
user    0m31.552s
sys     0m1.780s

$ diff -s <(sort fimo_HOCOMOCOv9_AHR_si.out) <(sort motifliquidator_HOCOMOCOv9_AHR_si.out)
Files /dev/fd/63 and /dev/fd/62 are identical
```

## Command line usage

```
$ motif_liquidator -h
usage: motif_liquidator [options] motif fasta|bam
version 1.6.2

Score DNA sequences against a motif, with exact same scores as MEME's FIMO.
For more info, see https://github.com/BradnerLab/pipeline/wiki/motif_liquidator

positional arguments:
  motif                   A MEME style position weight matrix file.
  fasta|bam               A fasta file or (sorted and indexed) bam file.

optional arguments:
  -b [ --background ] arg MEME style background frequency file.  Note that only
                          0-order background (single nucleotide) frequenceis 
                          are currently used (just like FIMO).  Backgrounds 
                          specified in the motif file are never used (just like
                          default FIMO behavior).
  -h [ --help ]           Display this help and exit.
  -o [ --output ] arg     File to write matches to. Output is fimo style for 
                          fasta input, and output is a (sorted/indexed) .bam 
                          for bam input.
  -r [ --region ] arg     .bed or .gff region file for filtering bam input.
  -u [ --unmapped-only ]  Only scores unmapped reads from bam.
  -p [ --print ] arg      For bams, additionally prints detailed fimo style 
                          output to stdout.  Specify '-p fimo' for fimo style 
                          output or '-p mapped-fimo' for the sequence name to 
                          include the chromosome and the for start/stop values 
                          to be the mapped positions.
```


## Developer Notes

### Compile from Source

For Ubuntu 14.04 and 16.04:

1. `sudo apt-get install git libbam-dev libboost-dev libboost-timer-dev libgoogle-perftools-dev libtbb-dev samtools cmake libz-dev libhdf5-serial-dev libboost-program-options-dev libboost-filesystem-dev libboost-system-dev unzip g++`
2. `git clone -b motif_liquidator_matrix https://github.com/BradnerLab/pipeline.git`
3. `cd pipeline/liquidator`
4. `make cpp_test && make`
5. `./cpp_test`
6. verify last line of cpp_test output says `[  PASSED  ]`

### Creating Binaries For Distribution

First build from source, then copy all the used libraries into a zip, or just update a previously packaged zip.

E.g. 

```
liquidator$ cat /etc/issue
Ubuntu 14.04.5 LTS \n \l
liquidator$ mkdir liquidator_ubuntu_14_04_latest
liquidator$ ldd motif_liquidator
	linux-vdso.so.1 =>  (0x00007ffc4c42c000)
	libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f1bc4803000)
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f1bc45e5000)
	libtbb.so.2 => /usr/lib/libtbb.so.2 (0x00007f1bc43b0000)
	libboost_program_options.so.1.54.0 => /usr/lib/x86_64-linux-gnu/libboost_program_options.so.1.54.0 (0x00007f1bc4142000)
	libboost_filesystem.so.1.54.0 => /usr/lib/x86_64-linux-gnu/libboost_filesystem.so.1.54.0 (0x00007f1bc3f2c000)
	libboost_system.so.1.54.0 => /usr/lib/x86_64-linux-gnu/libboost_system.so.1.54.0 (0x00007f1bc3d27000)
	libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f1bc3a23000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f1bc371d000)
	libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f1bc3506000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f1bc313e000)
	/lib64/ld-linux-x86-64.so.2 (0x000055ca23719000)
jdimatteo@bb8:~/dev/motifliquidator/liquidator$ ldd motif_liquidator
	linux-vdso.so.1 =>  (0x00007fff658e8000)
	libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007fca772c5000)
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fca770a7000)
	libtbb.so.2 => /usr/lib/libtbb.so.2 (0x00007fca76e72000)
	libboost_program_options.so.1.54.0 => /usr/lib/x86_64-linux-gnu/libboost_program_options.so.1.54.0 (0x00007fca76c04000)
	libboost_filesystem.so.1.54.0 => /usr/lib/x86_64-linux-gnu/libboost_filesystem.so.1.54.0 (0x00007fca769ee000)
	libboost_system.so.1.54.0 => /usr/lib/x86_64-linux-gnu/libboost_system.so.1.54.0 (0x00007fca767e9000)
	libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007fca764e5000)
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007fca761df000)
	libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007fca75fc8000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fca75c00000)
	/lib64/ld-linux-x86-64.so.2 (0x000056160a5d0000)
liquidator$ mkdir liquidator_ubuntu_14_04_latest/liquidator_dependencies_20170321
liquidator$ cp /lib/x86_64-linux-gnu/libz.so.1 /lib/x86_64-linux-gnu/libpthread.so.0 /usr/lib/libtbb.so.2 /usr/lib/x86_64-linux-gnu/libboost_program_options.so.1.54.0 /usr/lib/x86_64-linux-gnu/libboost_filesystem.so.1.54.0 /usr/lib/x86_64-linux-gnu/libboost_system.so.1.54.0 /usr/lib/x86_64-linux-gnu/libstdc++.so.6 /lib/x86_64-linux-gnu/libm.so.6 /lib/x86_64-linux-gnu/libgcc_s.so.1 /lib/x86_64-linux-gnu/libc.so.6 /lib64/ld-linux-x86-64.so.2 liquidator_ubuntu_14_04_latest/liquidator_dependencies_20170321
liquidator$ cp bamliquidator bamliquidator_bins bamliquidator_regions cpp_test motif_liquidator liquidator_ubuntu_14_04_latest
liquidator$ git log -n1 > liquidator_ubuntu_14_04_latest/commit_version.txt
liquidator$ echo "export LD_LIBRARY_PATH=$PWD/liquidator_dependencies_20170321" > liquidator_ubuntu_14_04_latest/source_this_from_this_directory.sh
liquidator$ tar -czvf liquidator_ubuntu_14_04_latest.tar.gz liquidator_ubuntu_14_04_latest
# share on dropbox or something
```

## Performance Notes

Measurements were done on AWS EC2 instances
* [c4.8xlarge](https://aws.amazon.com/ec2/instance-types/): 36 hyper threads, high frequency Intel Xeon E5-2666 v3 (Haswell) processors 
* Ubuntu Server 16.04 LTS (HVM), SSD Volume Type - ami-f4cc1de2
* Provisioned IOPs SSD (IO1): 100 GiB and 5000 IOPS

### setup environment

```
sudo apt-get install git libbam-dev libboost-dev libboost-timer-dev libgoogle-perftools-dev libtbb-dev samtools cmake libz-dev libhdf5-serial-dev libboost-program-options-dev libboost-filesystem-dev libboost-system-dev unzip g++

wget https://www.dropbox.com/s/u3ykqnj48cyyytk/liquidator_ubuntu_16_04_latest.tar.gz
tar -xzf liquidator_ubuntu_16_04_latest.tar.gz
pushd liquidator
./cpp_test # all passed
popd

wget http://meme-suite.org/meme-software/4.11.3/meme_4.11.3_1.tar.gz
tar zxf meme_4.11.3_1.tar.gz
cd meme_4.11.3
./configure --prefix=$HOME/meme --with-url=http://meme-suite.org --enable-build-libxml2 --enable-build-libxslt
make
make test # note that several other meme tools failed but all fimo labeled tests reported passing
make install
export PATH=$HOME/meme/bin:$PATH

wget https://www.dropbox.com/s/83gi7y5c2yzbsoz/04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta
wget http://meme-suite.org/meme-software/Databases/motifs/motif_databases.12.15.tgz
tar -zxf motif_databases.12.15.tgz
```

### measurements

Cold run (while meme also installing):

```
/usr/bin/time -v motif_liquidator motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator.out
        Command being timed: "liquidator/motif_liquidator motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator_cold.out"
        User time (seconds): 3143.51
        System time (seconds): 21.96
        Percent of CPU this job got: 3449%
        Elapsed (wall clock) time (h:mm:ss or m:ss): 1:31.77
        Average shared text size (kbytes): 0
        Average unshared data size (kbytes): 0
        Average stack size (kbytes): 0
        Average total size (kbytes): 0
        Maximum resident set size (kbytes): 1492368
        Average resident set size (kbytes): 0
        Major (requiring I/O) page faults: 0
        Minor (reclaiming a frame) page faults: 514950
        Voluntary context switches: 2317
        Involuntary context switches: 18950
        Swaps: 0
        File system inputs: 0
        File system outputs: 1869568
        Socket messages sent: 0
        Socket messages received: 0
        Signals delivered: 0
        Page size (bytes): 4096
        Exit status: 0
```

Warm run 1 (nothing else running):

```
/usr/bin/time -v liquidator/motif_liquidator motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator.out
        Command being timed: "liquidator/motif_liquidator motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator.out"
        User time (seconds): 3122.78
        System time (seconds): 35.32
        Percent of CPU this job got: 3534%
        Elapsed (wall clock) time (h:mm:ss or m:ss): 1:29.35
        Average shared text size (kbytes): 0
        Average unshared data size (kbytes): 0
        Average stack size (kbytes): 0
        Average total size (kbytes): 0
        Maximum resident set size (kbytes): 1391660
        Average resident set size (kbytes): 0
        Major (requiring I/O) page faults: 0
        Minor (reclaiming a frame) page faults: 684352
        Voluntary context switches: 1617
        Involuntary context switches: 8009
        Swaps: 0
        File system inputs: 0
        File system outputs: 1869568
        Socket messages sent: 0
        Socket messages received: 0
        Signals delivered: 0
        Page size (bytes): 4096
        Exit status: 0

```

Warm run 2 (nothing else running):
```
ubuntu@ip-172-31-41-163:~$ /usr/bin/time -v liquidator/motif_liquidator motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator.out
        Command being timed: "liquidator/motif_liquidator motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta -o motifliquidator.out"
        User time (seconds): 3190.81
        System time (seconds): 50.04
        Percent of CPU this job got: 3464%
        Elapsed (wall clock) time (h:mm:ss or m:ss): 1:33.54
        Average shared text size (kbytes): 0
        Average unshared data size (kbytes): 0
        Average stack size (kbytes): 0
        Average total size (kbytes): 0
        Maximum resident set size (kbytes): 1421576
        Average resident set size (kbytes): 0
        Major (requiring I/O) page faults: 0
        Minor (reclaiming a frame) page faults: 953441
        Voluntary context switches: 3288
        Involuntary context switches: 7730
        Swaps: 0
        File system inputs: 0
        File system outputs: 1869568
        Socket messages sent: 0
        Socket messages received: 0
        Signals delivered: 0
        Page size (bytes): 4096
        Exit status: 0
```

Partly warmed run (ran after motif_liquidator so input files already cached in memory):

```
/usr/bin/time -v fimo -verbosity 1 -text -oc FIMO motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta > fimo.out                                 
Warning: text mode turns off computation of q-values
        Command being timed: "fimo -verbosity 1 -text -oc FIMO motif_databases/HUMAN/HOCOMOCOv9.meme 04032013_D1L57ACXX_4.TTAGGC.hg18.bwt.chr1.fasta"
        User time (seconds): 14007.83
        System time (seconds): 811.88
        Percent of CPU this job got: 99%
        Elapsed (wall clock) time (h:mm:ss or m:ss): 4:07:03
        Average shared text size (kbytes): 0
        Average unshared data size (kbytes): 0
        Average stack size (kbytes): 0
        Average total size (kbytes): 0
        Maximum resident set size (kbytes): 641932
        Average resident set size (kbytes): 0
        Major (requiring I/O) page faults: 0
        Minor (reclaiming a frame) page faults: 29749862
        Voluntary context switches: 5074
        Involuntary context switches: 18926
        Swaps: 0
        File system inputs: 0
        File system outputs: 1869896
        Socket messages sent: 0
        Socket messages received: 0
        Signals delivered: 0
        Page size (bytes): 4096
        Exit status: 0
```