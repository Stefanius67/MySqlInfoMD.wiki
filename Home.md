## Overview

This class can generate a complete documentation of a MySQL database in Markdown format.
In the MD format the documentation can be made available for everyone who is involved 
in an project containing a MySQL database. There are various scenarios:
- The easies way is just make the files accessible at the filesystem/fileserver
- More comfortable can be a webbased publication as part of an intra- or extranet 
  since the MD format is wide supported
- Or you can integrate it into other proprietaire layers (i.e. wikis, 
  documentation systems, ...)

The report contains 
1. An overview file with links to datail files for
   - tables
   - views
   - procedures
   - functions
   - trigger
2. Details for tables and views
   - all fields with datatype and keydefinition, nullable, defaultvalue
   - defined triggers
   - defined constraints
     - tables referenced by this table
	 - tables that references this table
3. Details for precedures, functions and trigger
   - create statement containing all infos

