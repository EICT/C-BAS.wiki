## Installation
For use as a user-agent, C-BAS requires a patched version of Expedient developed under the [FP7 FELIX](http://http://www.ict-felix.eu/) project. The source code and installation guides for this modified Expedient are available here(http://dana-i2cat.github.io/felix/).

## Configuration
* Change C-BAS host name
   * In Expedient's `localsettings.py` file (see [Clearinghouse parameters in Expedient](https://github.com/dana-i2cat/felix/wiki/GUI_configuration#clearinghouse-parameters))

* Copy credentials to Expedient's FAPI credentials directory, e.g.,

   ```
# Move to path where C-BAS is installed
cd /opt/felix/cbas
# Copy newly generated credentials
cp test/creds/expedient* /opt/felix/ocf/expedient/src/python/expedient/clearinghouse/fapi/creds/
   ```

##Run
* Restart Apache service
* Now login to Expedient using username & password and download your certificate & private key available under the "*Account > Manage certificates*" section.
* Once you have the certificate and private key downloaded, log out of Expedient and log in again choosing the "*Certificate-based login*" option.