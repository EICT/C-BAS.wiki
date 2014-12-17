#Installation guide

### Environment

This software is based on AMsoil, please refer to the [installation guide there](https://github.com/fp7-ofelia/amsoil/wiki/Installation).  
Please follow at least the "Base" and "Plugins" steps.

### Dependencies

Please install [Swig](http://www.swig.org/) (needed for the M2Crypto Python package). Ohouse currently relies on a [MongoDB](mongodb.org) database running on the local host (and default port).

Python dependencies can then be installed using `pip install -r requirements.txt`.  

## Run

Fire up the server via `python src/main.py` and install the packages which are not found.

Note that sometimes the output is only given to the log in `log/amsoil.log`.

### Additional

* Copy the following files and adjust the entries as required
    * The `deploy/config.json.example` to `deploy/config.json` 
    * The `deploy/registry.json.example` to `deploy/registry.json` 
    * The `deploy/supplementary_fields.json.example` to `deploy/supplimentary_fields.json` 

* Either
  * Install trust root certificates to `deploy/trust` (as pem) and a admin cert (`admin-key.pem` and `admin-cert.pem`) to `admin`.
  * Or create test certificates and credentials and copy them to the respective places (see `test/creds/TODO.md`).
* Run the server with `python src/main.py`
* In a new cosole run the config client `python admin/config_client.py --interactive` and make change according to your setup

### Test drive

You may run the `xx_tests.py` scripts in `test/unit` to make sure everything works fine.
The test scripts assume that there are test certificates and credentials in `test/creds` (for creating them please see `test/creds/TODO.md`).

## Architectural decisions

* Please see the `ofed` - `plugin.py` for considerations on how to protect information regarding authZ.
* Ohouse will support both [v1](http://groups.geni.net/geni/wiki/CommonFederationAPIv1) and [v2](http://groups.geni.net/geni/wiki/CommonFederationAPIv2) of the Uniform Clearinghouse API. This is realized through different service endpoints for each version.

## FELIX Setup
After going through above installation procedure, please perform following steps
* Generate certificates if you have not done yet, i.e., run script available at `test/creds/gen-certs.sh`.
* Copy credentials to Expedient's FAPI credentials directory, i.e.,
   `cp test/creds/expedient* /opt/felix/expedient/src/python/expedient/clearinghouse/fapi/creds/`

* Run C-BAS server forever from Ohouse directory: `python src/main.py`
* Now login to Expedient using username & password and download your certificate & private key available under `Account->Manage certificates`  
* Once you have certificate and private key downloaded, logout of Expedient and login again choosing certificate based login option.