* Ticket: https://github.com/nasa/fprime/issues/4270
* Review  https://github.com/nasa/fprime/blob/devel/CONTRIBUTING.md
* Follow instructions on https://nasa.github.io/fprime/INSTALL.html on how to install an existing project
  * cd /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA
  * mkdir crc-prmDb
  * cd crc-prmDb
  * pip  install fprime-bootstrap
  * fprime-bootstrap clone git@github.com:odacindy-fprime/fprime.git
    *      [INFO] Cloning out F´ project in /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb ...
           [INFO] Creating virtual environment in /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/fprime-venv ...
           Congratulations! You have successfully created a new F´ project.

           A git repository has been initialized and F´ has been added as a
           submodule, you can now create your first commit.

           Get started with your F´ project:

           -- Remember to always activate the virtual environment --
           cd /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime
           . fprime-venv/bin/activate

           -- Create a new component --
           fprime-util new --component

           -- Create a new deployment --
           fprime-util new --deployment

  * go to project directory and activate venv
    * cd /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime
    * . fprime-venv/bin/activate
  * Create a new deployment (note that you should be in the project directory, which is /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime)
    * fprime-util new --deployment  (see https://wiki.jpl.nasa.gov/display/msrsrl/FPRIME+Map and search for 'build deployment') 
      * <img width="819" height="188" alt="image" src="https://github.com/user-attachments/assets/8367bab2-b31b-4604-b7d7-584552ec6edc" />
  * Generate the build environment for the project/deployment
    * fprime-util generate  ((note that you should be in the project directory, which is /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime)
      *     (fprime-venv) MT-207201:fprime coda$ fprime-util generate
            [INFO] Generating build directory at: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native
            etc.
            -- [python3] python3 found at: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/fprime-venv/bin/python3
            etc.
            -- [FPRIME] Module locations: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native/F-Prime/Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native
            -- [FPRIME] Installation directory: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-artifacts
            etc.
            -- Adding Library: MyDeployment_Top
            -- Adding Deployment: MyDeployment
            -- Build files have been written to: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native
  * build project
    * fprime-util build
      *     -- Installing: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-artifacts/Darwin/MyDeployment/dict/MyDeploymentTopologyDictionary.json
            etc. 
  * go to deployment directory and build (actually, this was not needed since it was up-to-date)
    * cd /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/MyDeployment
    * fprime-util build
  * Go to the deployment directory and run gds
    * cd /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/MyDeployment
    * fprime-gds (which brought up GDS in a browser the the green do appears)
    * Try to send command and check evrs and channels   (this worked)
  * Now create branch
    * go to top level of the fprime project
      * cd /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime
      * git checkout -b issue-4270-addCrcChkToPrmDb
  *


 








Questions for Fprime Team
* Where to find the Onboarding Collective Notes link: See Quick Links at this web page: https://github.jpl.nasa.gov/FPRIME/fprime-open-source-review/wiki
* Where to find the open source contributing.md page:   https://github.com/nasa/fprime/blob/devel/CONTRIBUTING.md










