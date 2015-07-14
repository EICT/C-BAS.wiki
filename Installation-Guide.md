# Dependencies

## Linux Packages
* [Swig](http://www.swig.org/) (needed for the M2Crypto Python package)
* [MongoDB](http://mongodb.org) database running on the local host and default port
* Python-pip, Python-dev and Libffi-dev are required to install Python packages in next step
* Xmlsec1 is used to digitally sign XML documents

For Debian and Ubuntu distributions following command should install above packages

`apt-get install swig mongodb python-pip python-dev libffi-dev xmlsec1 git`

## Python Packages
Python dependencies can then be installed using `pip install -r requirements.txt`.  

# Configuration

* Copy the following files and adjust the entries as required
    * The `deploy/config.json.example` to `deploy/config.json` 
    * The `deploy/registry.json.example` to `deploy/registry.json` 
    * The `deploy/supplementary_fields.json.example` to `deploy/supplimentary_fields.json` 
* Change C-BAS host name
   * In file `src/plugins/flaskrpcs/plugin.py` (line #19, under the config key `flask.cbas_hostname`)
   * In file `deploy/registry.json` (lines #27, #34 under the config key `service_urn`)
* Generate certificates by running script available at `test/creds/gen-certs.sh` (**IMPORTANT**: When asked for C-BAS hostname/authority, provide the same input as you gave in above step)

   ```
# Move to path where C-BAS is installed
cd <path to C-BAS>
# Run script from there
sh test/creds/gen-certs.sh
   ```

# Run

Fire up the server via `python src/main.py` and install any packages which are not found.

Note that sometimes the output is only given to the log in `log/eisoil.log`.

## Test drive

* Once C-BAS is running, you may run the `xx_tests.py` scripts under the `test/unit` folder to make sure everything works fine.
**NOTE**: Some tests assume 'clean-slate' database therefore if some tests fail, delete the `ohouse` database inside mongo and run the tests again.

   ```
# Access MongoDB
mongo
# Set into proper database
>>> use ohouse
# Delete database
>>> db.sa.drop()
   ```

## Additional
* In a new console run the config client `python admin/config_client.py --interactive` and make change according to your setup

# Architectural decisions
* Please see the `ofed` - `plugin.py` for considerations on how to protect information regarding authZ.
* C-BAS has dropped support for [v1](http://groups.geni.net/geni/wiki/CommonFederationAPIv1) and currently only [v2](http://groups.geni.net/geni/wiki/CommonFederationAPIv2) of the Uniform Clearinghouse API is supported.