## Compliance & Validation of data

[measures-cetb-file-description on Mary Jo Brozik's GitHub Repository](https://github.com/mjbrodzik/measures-cetb-file-description) <br />
Basic idea for CETB ESDR records is to increase the spatial resolution up to 3.125 km for the highest frequency channels and to satisfy modern Climate Data Record (CDR) requirements as defined by the National Research Council. The CETB ESDR records are defined on the EASE-Grid 2.0 map projections and derived with numerically efficient image-reconstruction techniques

Early requirements for Calibrated, Enhanced-Resolution Brightness Temperature (CETB) Earth System Data Record (ESDR), copied from Mary Jo Brodzik's GitHub link above:
> • Our output file definition will be acceptable for NSIDC DAAC to easily ingest our data set into ECS. <br />
 • We aim to keep file size maximum of 1 GB (larger files are allowed, but network speeds still aren't what they should be). <br />
 • We will follow netCDF-CF 1.6 conventions for all but the requirement that puts the lat/lon arrays into the file. <br />
 • Our output files will pass CF-compliance-checking for all but the lat/lon arrays. We will use Ed Armstrong's tool at JPL for compliance-checking. <br />
 • Each CETB file will contain 1 TB array variable, with associated ancillary variables according to gridding technique (1 TB grid per file). We may have a practical limit on the number of ancillary variables to include, limited by maximum file size. <br />
 • Each CETB file of the same type (projection, GRD, SIR, BGI) will contain the same file-level metadata. <br />
 • We will follow the DRY (Don't Repeat Yourself) principle: Metadata will not be duplicated at multiple places in the same file. One exception to this will be for time values which will be machine- and human-readable. <br />
 • Variable/attribute names will be CF-compliant whenever possible. <br />
 • Data arrays in our NetCDF files will be convertible to geoTIFF format using standard GDAL command-line utilities. <br />

[Net CDF4 Metadata Compliance Checker](https://podaac-tools.jpl.nasa.gov/mcc/)

https://oiip.jpl.nasa.gov/