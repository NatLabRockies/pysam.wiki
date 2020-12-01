## First time setup
If this is your first time building NREL-PySAM from source, you will need to build the SAM_api libraries. In order to do this, run the [SAM build steps](https://github.com/NREL/SAM/wiki) with the following modifications:

1. When cloning repositories ([step 5.2](https://github.com/NREL/SAM/wiki/Windows-Build-Instructions#5-clone-sam-code-repositories)), also clone pysam (this repository) in the same directory. The cloned folder should be named pysam.
2. When setting environment variables ([step 6.3](https://github.com/NREL/SAM/wiki/Windows-Build-Instructions#6-set-environment-variables)), add one additional variable for pysam:
   <table>
   <tr><td>PYSAMDIR</td><td>...\sam_dev\pysam</td></tr>
   </table>
3. Running CMake

     * Windows

         When running the CMake command to generate the visual studio solution ([step 7.4](https://github.com/NREL/SAM/wiki/Windows-Build-Instructions#7-run-cmake-to-generate-sam-vs-2019-project-files)), omit the setting that disables the API, as shown in the command below:
          ```
          cmake -G "Visual Studio 16 2019" -DCMAKE_CONFIGURATION_TYPES="Debug;Release" -DCMAKE_SYSTEM_VERSION=10.0 -DSAMAPI_EXPORT=1 .. 
          ```
         Continue with the build in step 8. Doing an entire build including exporting the API takes upwards of 45 minutes, so please be patient.

     * Linux

         At the [install-lk-wex-ssc-then-sam](https://github.com/NREL/SAM/wiki/Linux-Build-Instructions#5-install-lk-wex-ssc-then-sam) step, change the `cmake` instruction to:

          ```
          cmake .. -DCMAKE_BUILD_TYPE=<Debug;Release> -DSAMAPI_EXPORT=1 -DSAM_SKIP_AUTOGEN=0
          ```

     * Mac
    
         Modify the `cmake_setup_clean.sh` in the [Build SAM](https://github.com/NREL/SAM/wiki/Mac-Build-Instructions#build-sam) instructrions to enable `SAM_api` and to add `SAMAPI_EXPORT=1` by changing the last two lines:
          ```
          rm -rf $SSCDIR/build && mkdir $SSCDIR/build && cd $SSCDIR/build && cmake .. -DCMAKE_BUILD_TYPE=Release -DSAM_SKIP_TOOLS=1 -DSAM_SKIP_TESTS=1 -DSAMAPI_EXPORT=1 && cmake --build . -j8 --target ssc
          rm -rf $SAMNTDIR/build && mkdir $SAMNTDIR/build && cd $SAMNTDIR/build && cmake .. -DCMAKE_BUILD_TYPE=Release -DSAM_SKIP_TOOLS=1 -DSAMAPI_EXPORT=1 && make -j8 
          ```
Once the build is finished, you should have the SAM and ssc libraries relevant to your system (`libssc.so` and `libSAM_api.so` on Unix and `ssc.dll, ssc.lib` and `SAM_api.dll, SAM_api.lib` on Windows) in the folder `pysam/files`

## Installing NREL-PySAM Locally

Once you have completed the first time setup, you are ready to install pysam in your local environment. We recommend using a Python virtual environment (such as [Anaconda](https://www.anaconda.com/)) to install, since you may not be able to install NREL-PySAM to a system environment without administrator privileges. 

From the pysam folder, run:

```
python setup.py install
```

This will compile the pysam c files, and copy files from the SAM API into files/defaults. In order to test the installation, run:

```
python benchmark.py
```

**Running Unit Tests**

The following packages are required to run the tests:

* pytest
* matplotlib
* pympler
* pandas
* requests

And their associated dependencies. The tests can be run on the command line with:

```
pytest tests
```

## Binary Distributions 

First, update RELEASE.md with changes in this version and update Version info in `files/version.py` 

### Shell scripts

The shell scripts `build_unix.sh` is intended to be run on a Mac with Docker installed. `build_unix.sh` will build the distributions for Mac then use a `manylinux1` container to run `build_manylinux.sh`. The resulting `.whl` files will be in `pysam/dist`.

On Windows, the batch script `build_win.bat` accomplishes the same.


### Individual instructions

1. PyPi Wheels
	- Mac & Windows
		```
		python setup.py bdist_wheel
		python setup_stubs.py bdist_wheel
		```

	- manylinux
                in the directory where `ssc` and `sam` are:
		```
		docker pull quay.io/pypa/manylinux1_x86_64
		docker run -it -v $(pwd):/io quay.io/pypa/manylinux1_x86_64
		```
		- set SSCDIR, SAMNTDIR, PYSAMDIR env vars
                - install cmake
                        ```
                        /opt/python/cp37-cp37m/bin/pip install cmake
                        ln -s /opt/python/cp37-cp37m/bin/cmake /usr/bin/cmake
                        ```
		- build libSAM_api.so and libssc.so: cd to a new build directory `build_linux_ssc`:
			```
			cmake ${SSCDIR} -DCMAKE_BUILD_TYPE=Export -DSAM_SKIP_TOOLS=1 -DSAMAPI_EXPORT=1 -DSAM_SKIP_TESTS=1 ../ssc/
			```
		- repeat for sam build directory `build_linux_sam`. The autogen is skipped if the include, modules, src files in `sam/api` are up-to-date:
			```
			cmake ${SAMNTDIR}/api -DCMAKE_BUILD_TYPE=Export -DSAMAPI_EXPORT=1 -DSAM_SKIP_AUTOGEN=0 ../sam/api
			```
		- copy `libssc.so` and `libSAM_api.so` into ${PYSAMDIR}/files
                - remove the python folders less than version 3.5 from /opt/python/
		- in ${PYSAMDIR} build for Python 3.5+: 
			```
			for PYBIN in /opt/python/*/bin; do
				"${PYBIN}/python" setup.py bdist_wheel
				"${PYBIN}/python" setup_stubs.py bdist_wheel
  			done
		  	```
		- testing: using pip pytest and pympler:
                        ```
                        /opt/python/cp35-cp35m/bin/python setup.py install
                        /opt/python/cp35-cp35m/bin/python -m pytest tests/*
                        ```

		- note: auditwheels does not work for this package since copies libSAM_api and libssc for each module... so manually rename wheels to `manylinux1`

	- Uploading
		```
		twine upload <files>
		```

2. Anaconda

    - Conda packages are building using a conda recipe. The recipe depends on the PyPi package of the same version, so the PyPi wheel files should be distributed first. The shell script [here](https://github.com/NREL/pysam/blob/master/build_conda.sh) builds for Python version 3.5-3.8.
