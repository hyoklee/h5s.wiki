# NAME
h5search -- a tool that can index and query a large collection of HDF5 files and sends result to Elastic Search and other Bigdata processing friendly format.

# Usage

*  h5search [-r] [directory or file] [mapping.yml] [] query
*  h5search -c index.h5 or elastic search endpoint URL

# Description 

  h5search tool utilizes H5Q APIs. 

*   -c Create index. By default, index file will be index.h5. 
*   -r Recursively search directory
*   -g group only
*   -a attribute only
*   -d dataset name only


