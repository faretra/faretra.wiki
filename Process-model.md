The process model contains 2 classes:
* ProcessDescription
* ProcessParameter

The process description contains a list of process parameters.
Each process parameter contains a name and a list values.
As it aims to address generic command line formats, it supports parameter prefix, custom name-value separator string ('=') and multiple values separator string (',').