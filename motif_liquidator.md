## Motif Liquidator: High Performance Motif Analysis in FASTA and BAM DNA sequences

* up to 80x faster than [MEME FIMO](http://meme-suite.org/doc/fimo.html)
    * supports [MEME motif format](http://meme-suite.org/doc/meme-format.html)
    * exact same results as FIMO (down to the same floating point precision)
* multithreaded and scalable to take advantage of modern hardware
* optimized/tuned C++ code
* Permissive/Free Licensing with [MIT License](https://opensource.org/licenses/MIT)

## Quick Start

1. Download binaries for a supported platform or [compile from source](#compile-from-source)

## Compile from Source

For Ubuntu 14.04:

1. `sudo apt-get install git libbam-dev libboost-dev libboost-timer-dev libgoogle-perftools-dev libtbb-dev samtools cmake libz-dev libhdf5-serial-dev libboost-program-options-dev libboost-filesystem-dev libboost-system-dev`
2. `git clone -b motif_liquidator_matrix https://github.com/BradnerLab/pipeline.git`
3. `cd pipeline/liquidator`
4. `make cpp_test && make`
5. `./cpp_test`
6. verify last line of cpp_test output says `[  PASSED  ]`
7. for usage, review output of `./motif_liquidator -h`