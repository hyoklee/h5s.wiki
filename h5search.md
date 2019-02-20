# NAME
h5search -- a tool that can index and query a large collection of HDF5 files and send query result to Elastic Search and other Bigdata processing friendly format.

# Usage

*  h5search [-adgrs] [directory or file] [mapping.yml] query
*  h5search -c [index.h5] [query]
*  h5search -c es_conf.yml es_url [query]

# Description 

  h5search tool utilizes H5Q APIs. Query is a regular expression but can be SQL. Contribution for other query language (e.g., OPeNDAP constraint expression, MATLAB, Perl, IDL, etc.) support is welcome.
  
  If HDF5 is built with S3/Hadoop VFD, h5search can index and query files in S3/Hadoop. 
  If directory is missing, it will look for HDF5 files under current working directory.

*   -a attribute only
*   -c create index. By default, index file will be index.h5. If URL and YML file are provided, index will be written to Elastic Search.
*   -d dataset name only
*   -g group only
*   -r recursively search directory
*   -s use SQL syntax for query

  

