* Leonardo fprime - commit history around time of CRC PrmDB change https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commits/devel/?after=a056e335bddb14a1abfe419cfedc0784996f0de9+4829
Ticket: https://github.com/nasa/fprime/issues/4270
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
  *  IMPORTANT: Here are the changes Tim made when he made the CRC file changes: 
     * See https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commits/devel/Svc/PrmDb
       * first commit: https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/61e4772c73052368525edddb431025da7f7bcf5c
       * second commit: https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/631f4b906ce6da43ca4ddc46809932fb41f6c12b
       * third commit: https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/fab7372f8f6572f82e60c856ace50279f736ac7f
       * merge into development https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/e048da5d10abd984230f695a9ddcd0789b547192
       * maybe? see git log 
         commit 4141d3475005c1bb47b9352e804cf9a65e5d8369
         Author: Gene <mereweth@jpl.nasa.gov>
         Date:   Wed Aug 22 12:17:38 2018 -0700
         Print unsigned crc into file; remove CURRENT symlink if it exists; add lineidx to startup log EVR in case delivered out of order
       * maybe? see  git log
         commit 2ff0cec8614859ea692410ae16184a88bce8446a (origin/fix/better-crc-32)
         Author: M Starch <Michael.D.Starch@jpl.nasa.gov>
         Date:   Wed Oct 31 17:14:24 2018 -0700
         nn/crmstarch: test update to add a safer CRC32

  * IMPORTANT: there was a change in symbols from the PrmDb code in Leonardo https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/tree/devel/Svc/PrmDb versus the current fprime project https://github.com/odacindy-fprime/fprime/tree/devel/Svc/PrmDb
    * This change in symbol naming was documented in https://github.com/odacindy-fprime/fprime/blob/devel/Svc/PrmDb/changed-symbols.txt
      * Leonardo
        * PRM_WRITE_OPEN  foundin PrmDbComponentAi.xml, PrmDbEvrDict.xml and PrmDbImpl.cpp
      * Current fprime 
        * OPEN - found in PrmDb.fpp and PrmDbImpl.cpp
  * In PrmDb.fpp 
    * Add to enum PrmReadError
       * CRC, CRC_SIZE, CRC_BUFFER, SEEK_ZERO
    * Add to enum PrmWriteError
       * CRC_PLACE, CRC_REAL
  * In PrmDbEventDict.fppi
    * Add PrmFileBadCrc EVR in current fprime that corresponds to the PrmFileBadCrc EVR found https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/61e4772c73052368525edddb431025da7f7bcf5c in file Svc/PrmDb/PrmDbComponentAI.xml
      
      <img width="486" height="137" alt="image" src="https://github.com/user-attachments/assets/b23f7b57-c955-41d2-b930-fb4ca837a962" />

  * In PrmDbImpl.cpp
    * Add <Utils/Hash/libcrc/libz_crc.h> include file 
      * #include <Utils/Hash/libcrc/lib_crc.h>
    * Add "write  placeholder for  the CRC" in PRM_SAVE_FILE_cmdHandler()
      <img width="548" height="146" alt="image" src="https://github.com/user-attachments/assets/2c098ada-e351-48bd-9d87-c64c1a19c2c7" />
    * Add "add delimiter to CRC" call in PRM_SAVE_FILE_cmdHandler()
      <img width="399" height="46" alt="image" src="https://github.com/user-attachments/assets/cd0bf628-1d91-4dde-97d4-f5683fa71dcf" />
    * Add a few computeCrc calls in PRM_SAVE_FILE_cmdHandler()
      <img width="899" height="753" alt="image" src="https://github.com/user-attachments/assets/27e0a756-74a8-4eca-b7fa-1d03befbab7a" />
    * Add "seek to beginning and write CRC value" in PRM_SAVE_FILE_cmdHandler()
      <img width="618" height="145" alt="image" src="https://github.com/user-attachments/assets/c012cac1-1121-424c-85bc-48b2d49188f7" />
    * Add "read CRC from beginning of file" to readParamFileImpl().  NOTE: in leonardo it was in readParamFile()
       <img width="794" height="708" alt="image" src="https://github.com/user-attachments/assets/65f41c75-94ce-4453-be65-0af54b6d434d" />
    * Add computeCrc() method
      <img width="535" height="130" alt="image" src="https://github.com/user-attachments/assets/bb98f379-45fe-4a42-841c-f491142203b9" />
  * In PrmDbImpl.hpp 
    * add m_crcBuffer and computeCrc() method 
      <img width="609" height="100" alt="image" src="https://github.com/user-attachments/assets/863bc949-d163-4c81-9dfb-376a69d8669f" />
  * In config/PrmDbImplCfg.hpp  (/Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/default/config
) 
    *  Add PRMDB_CRC_BUFFER_SIZE 
       <img width="852" height="100" alt="image" src="https://github.com/user-attachments/assets/c94f5b60-0fc2-4f3b-bfc3-2149f565728f" />
  * Get a clean build and make sure GDS still works
    * cd /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/MyDeployment
    * fprime-util build
    * fprime-gds (which brought up GDS in a browser the the green do appears)
    * Try to send command and check evrs and channels   (this worked)






 



      




 








Questions for Fprime Team
* what type should I change the NATIVE_UINT_TYPE  in computeCrc  to?  see https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/61e4772c73052368525edddb431025da7f7bcf5c at the bottom of the  PrmDbImpl.cpp file   FwSizeType??
  <img width="632" height="157" alt="image" src="https://github.com/user-attachments/assets/8e15f48f-0426-4f97-8f12-ee38fb55d531" />












