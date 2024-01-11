### Prerequisite
* The geocat `schemas` folder must exist at the root level
* The `schxslt-1.5.2` folder must exist at the root level. This is a set of xsl stylesheets to compile schematron into xsl files.

### Running
Run the `process_schematron.py` python program. This will process only schematron in the config : `api/gm03_validator/config.py`.

### XSLT 2.0
The gm03-validator can only run XSLT 1.0, make sure that no XSLT 2.0 is used in the created xsl files. If it does, change it into 1.0.