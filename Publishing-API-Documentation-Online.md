## Updating SUSE Manager API Documentation and Posting Online ##

SUSE Manager 3, 3.1, 3.2 (SLE 12 SP1, SP2, and SP3 example) and 4.0:

### 4.0 ###

* From `https://build.suse.de/package/binary/download/SUSE:SLE-15-SP1:Update:Products:Manager40/spacewalk-java/standard/` download `spacewalk-java-apidoc-sources-4.0.21-1.1.noarch.rpm`.
* `unrpm -v spacewalk-java-apidoc-sources-4.0.21-1.1.noarch.rpm`
* `daps --styleroot="/usr/share/xml/docbook/stylesheet/suse2013-ns" -m usr/share/doc/packages/spacewalk-java/xml/susemanager_api_doc.xml pdf`
* Copy it to external-tree and ping the docserv maintainers.

### 3, 3.1, 3.2 (SLE 12 SP1, SP2, and SP3 example) ###
```
# rename existing directory
old binaries

# checkout the official binary packages
# The following getbinaries command is for SUSE Manager 3.0 
iosc getbinaries SUSE:SLE-12-SP1:Update:Products spacewalk-java standard x86_64

# SUSE Manager 3.1 is based on SLES12-SP2; download spacewalk-java-apidoc-sources-*.noarch.rpm, e.g.:
# You can get the package directly from the correct repository.
http://download.suse.de/ibs/SUSE:/SLE-12-SP2:/Update:/Products:/Manager31:/Update/standard/noarch/spacewalk-java-apidoc-sources-2.7.46.18-2.38.1.noarch.rpm

# SUSE Manager 3.2 is based on SLES12-SP3; download spacewalk-java-apidoc-sources-*.noarch.rpm, e.g.:
# You can get the package directly from the correct repository.
http://download.suse.de/ibs/SUSE:/SLE-12-SP3:/Update:/Products:/Manager32:/Update/standard/noarch/spacewalk-java-apidoc-sources-2.8.78.13-3.13.1.noarch.rpm

# unpack the docbook file
unrpm -v binaries/spacewalk-java-apidoc-sources*
# or:
unrpm -v http://download.suse.de/ibs/SUSE:/SLE-12-SP3:/Update:/Products:/Manager32:/Update/standard/noarch/spacewalk-java-apidoc-sources-2.8.78.13-3.13.1.noarch.rpm
# ==>
# usr/share/doc/packages/spacewalk-java/xml/susemanager_api_doc.xml

# build the PDF with daps (with --styleroot, this is very slow):
daps --styleroot="/usr/share/xml/docbook/stylesheet/suse2013-ns" \
  -m usr/share/doc/packages/spacewalk-java/xml/susemanager_api_doc.xml pdf
```
