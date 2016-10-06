**NAME**
* **SDM library** - the SDM presents novel algorithms to efficiently predict block boundaries and a runtime system that   enables efficient block-level parallel decompression. The SDM execution model features speculative pipelining with three stages: Scanner, Decompressor, and Merger.
* **SDM_bzip2** – parallel decompressor using SDM

**SYNOPSIS**
* `#include <papl.h>`
* `struct PAPL conf;`
* `conf.scan = bzip2_scan;`
* `conf.decompress = bzip2_do_work;`

**DESCRIPTION**
* The SDM API functions are classified into two categories. The first category includes functions already implemented by SDM to initiate and orchestrate pipeline execution. The second category defines interface functions that encapsulate algorithm-specific prediction and decompression codes and must be implemented by the programmer.

**System Functions**
|Operation|Description|
|---|---|
|init(conf)| Read file size and create queue. If the commit mode is DIST, allocate some buffer|
|destroy(conf)|	Destroy the created queue and buffers|


**User Functions**
|Operation|Description|
|---|---|
|next_pos = predict_boundary(conf.in_file, pos, conf.chunk_size, &eof)|	Find the boundary of block in compressed stream by using prediction algorithm|
|decompress_chunk(conf.in_file, pos, &err, &real_pos)|	Decompress a given chunk and calculate the real pos|

Configuration parameters for SDM execution are defined in conf structure. chunk size specifies the amount of work dispatched to a decompressor process at a time in independently decompressible units (IDUs). The IDU of bzip2 is a compressed block; the IDU of gzip is a group of blocks beginning with a stored block; the IDU of H.264 is an IDR-frame group. 
Parameter	Type	Default	Description
process_num	int	4	Number of decompressor processes
chunk_size	int	1	Chunk size in independently decompressible units
commit_mode	enum	CENT	Commit mode: CENT (centralized), DIST (distributed)
in_file	char*	Input file	Name of input file
out_file	char*	Output file	Name of output file

RETURN VALUES
The predict_boundary function returns the starting position of the next chunk, which is sent to both decompressor stage (for decompression) and merger stage (for misspeculation detection). The merger process is responsible for misspeculation detection and recovery. It compares the predicted pos value received from the scanner process with the corresponding, non-speculative pos value received from a decompressor process.
If a misspeculation is detected, all speculative scanner and de- compressor processes are squashed, and the rest of the program is sequentially executed. It is our design decision not to restart parallel execution since the prediction algorithms 

AUTHORS
Hakbeom Jang <hakbeom@.skku.edu> and Channoh Kim <channoh@skku.edu> 
Parallel Architecture and Programming Lab, Sungkyunkwan University

ACKNOWLEDGMENT
The development of this package was supported by the IT R&D program of MKE/KEIT (No. 10041244, SmartTV 2.0 Software Platform).
