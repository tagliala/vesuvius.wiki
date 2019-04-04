Because.

```sh
# Step 1
heroku run /bin/bash
GEOS_VERSION=3.6.1
curl -O http://download.osgeo.org/geos/geos-${GEOS_VERSION}.tar.bz2
tar -xjvf geos-${GEOS_VERSION}.tar.bz2
cd geos-${GEOS_VERSION}
./configure --prefix=/app/.heroku/vendor
make && make install
tar -C /app/.heroku/vendor/ -czvf geos-${GEOS_VERSION}-heroku.tar.gz .

# Convert binaries to base64
openssl base64 -in geos-${GEOS_VERSION}-heroku.tar.gz -out base64.txt

# Clear the console with CTRL+K and print the file to stdout
cat base64.txt

# Copy & Paste the stdout to a local file, removing the bash output
# Remember the empty line at the end of file
# This is a manual task

# Check local md5 checksum of encoded file and compare with heroku’s one
md5sum base64.txt

# Decode base64 to binaries
openssl base64 -d -in base64.txt -out geos-3.6.1-heroku.tar.gz

# Double check local md5 checksum of .tar.gz file and compare with heroku’s one
md5sum geos-3.6.1-heroku.tar.gz
```