* Example of prmDb CRC change in Leonardo  https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/61e4772c73052368525edddb431025da7f7bcf5c  (see Svc/PrmDb/test/ut/xxxx)
* Unit Testing Documentation:  
  * https://fprime.jpl.nasa.gov/devel/docs/user-manual/overview/unit-testing/#unit-testing
  * https://fprime.jpl.nasa.gov/latest/tutorials-led-blinker/docs/led-blinker/#6-led-blinker-unit-testing
* How to run Unit Tests: https://github.com/nasa/fprime/blob/devel/CONTRIBUTING.md (see "Run Tests" section)
* https://fprime.jpl.nasa.gov/latest/docs/user-manual/overview/development-practice/#develop-ports-and-components  (see "Component Unit Testing")
* [Svc::PrmDb Component](https://fprime.jpl.nasa.gov/latest/Svc/PrmDb/docs/sdd/#1-introduction)
* [Leonardo's Svc::PrmDb Component documentation](https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/blob/devel/Svc/PrmDb/docs/sdd.md)
* Where to find macros and other methods used by the F' Unit Test Framework
  * Fw/Test/UnitTestAssert.hpp
  * Fw/Test/UnitTest.hpp - contains macros TEST_CASE(), REQUIREMENT(), and COMMENT() which all just print out print statements to stdout
* Note that "impl" is just a variable and that it is just calling a constructor for the PrmDbImpl class and that "tester" is also a variable and  is calling the constructor for PrmDbTester.
  <img width="767" height="332" alt="image" src="https://github.com/user-attachments/assets/87479aff-1db7-42bc-b61d-604958c283f8" />asi
  * So, basically this line in PrmDbTestMain.cpp, line 26:     Svc::PrmDbImpl impl("PrmDbImpl"); is calling the constructor in PrmDbImpl.cpp  shown below:
    <img width="791" height="249" alt="image" src="https://github.com/user-attachments/assets/4e8e26b4-88db-41e5-959b-8e4558ab6bf7" />
* Need to generate a unit test build cache (even if there are already existing unit tests, since it creates certain files that we will need in order to build when you have  a new fprime sandbox 
  * cd /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/svc/PrmDb
  * fprime-util  generate --ut
    (fprime-venv) MT-207201:PrmDb coda$ fprime-util generate --ut

    [INFO] Generating build directory at: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut
    -- [FPRIME] Module locations: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut/F-Prime/Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut
    -- [FPRIME] Installation directory: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-artifacts
    -- Build files have been written to: /Users/coda/Library/CloudStorage/OneDrive-JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut

* Need to build the unit tests  OR do the check below
  * fprime-util build --ut
* Next need to do a check which builds and runs the unit tests
  * fprime-util check
    [fprime-unit-test-check-output.docx](https://github.com/user-attachments/files/23945304/fprime-unit-test-check-output.docx)
* Where to find PrmDbGTestBase.hpp and cpp  and PrmDbgTesterBase.hpp and cpp
  * /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut/F-Prime/Svc/PrmDb
    <img width="859" height="192" alt="image" src="https://github.com/user-attachments/assets/f9aa4a67-3eea-4508-8eb0-f87f443b52d4" />
* clearDb method can be found in /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/Svc/PrmDb/PrmDbImpl.cpp
  <img width="597" height="206" alt="image" src="https://github.com/user-attachments/assets/b59d11aa-55bc-49d9-bb68-7f409a34f481" />
* [Svc::PrmDb component](https://fprime.jpl.nasa.gov/latest/Svc/PrmDb/docs/sdd/#3-design)
  * The Svc::PrmDb component stores parameter values in a table by parameter ID. 
  * When the parameter file is read, the ID and serialized value are extracted and placed in the table
  * If an error occurs during the file load, any entries not successfully loaded will return a status to the getPrm port of PARAM_INVALID will be returned, otherwise PARAM_OK.
  * When a new parameter value is written to the setPrm port, the table in memory is updated, and the flag indicating a valid value is set.
  * PRM_SAVE_FILE command, it saves the entire table to the file, overwriting the old values. Unless the file is written, any parameter updates will be lost when the software is restarted.
    <img width="749" height="330" alt="image" src="https://github.com/user-attachments/assets/c15a4263-a7f5-4c26-be1c-455b2ca54f0c" />
* [Leonardo Command and Event Dictionary](https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/blob/devel/Svc/PrmDb/docs/PrmDb.md)
* [Leonardo Unit Test Ouput](https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/blob/devel/Svc/PrmDb/test/ut/output/test.txt)
* PrmDbTester.cpp 
  * ------------------------------------------------------------------------------------------------------
  * set val = 0x10; and id = 0x21;  stat = pBuff.serializeFrom(val); which  sets  pBuff to  contain the value in val.
  * set REQUIREMENT  ID to PDB=003 
    <img width="752" height="79" alt="image" src="https://github.com/user-attachments/assets/60fc25d6-c7d0-4c63-9e8a-4c40656fdeef" />
  * this->invoke_to_setPrm(0, id, pBuff);  //  which sets the param DB to  have an  event with param ID  0x10  and value  0x10.
    * /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut/F-Prime/Fw/Prm/PrmSetPortAc.hpp
      <img width="287" height="170" alt="image" src="https://github.com/user-attachments/assets/f5360bb3-eb14-4488-bce2-fe58dbeedcda" />
    * line 46, invoke_to_setPrm() sends a message to the PrmDb component which includes the param ID and the serialized param buffer
  * this->m_impl.doDispatch();
    * /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut/F-Prime/Svc/PrmDb
/PrmDbComponentAc.cpp
    * doDispatch() 
      * receives msg from the (BLOCKING) queue, then de-serializes the message
      * gets the msgType
        * PRMDB_COMPONENT_EXIT: returns MSG_DISPATCH_EXIST
        * PINGIN_PING: This case handles asych input port pingIn by calling the pingIn_handler(portNum, key) of the DpCatalog class. 
        * SETPRM_PRMSET: handles asynch input port setPrm by calling  the setPrm_handler(portNum, id, val) in PrmDbImpl.cpp
          * setPrm_handler() - rejects param updates during non-idle file load states, updates the param in the active database, and issues EVR
          <img width="805" height="356" alt="image" src="https://github.com/user-attachments/assets/6f5c5192-dca0-4567-848c-840aac61c2e4" />
        * CMD_PRM_SAVE_FILE: handle PRM_SAVE_FILE command
          *  calls PRM_SAVE_FILE_cmdHandler(_opCode, _cmdSeq)  (found in Svc/PrmDb/PrmDbImpl.cpp)
        *  CMD_PRM_LOAD_FILE: handle PRM_LOAD_FILE  command
          * calls PRM_LOAD_FILE_cmdHandler(_opCode,  _cmdSeq, fileName, merge) in (found in Svc/PrmDb/PrmDbImpl.cpp)
        * CMD_PRM_COMMIT_STAGED: handle  PRM_COMMIT_STAGED command
  * ASSERT_EVENTS_SIZE(1);            says there is one param event
    ASSERT_EVENTS_PrmIdAdded_SIZE(1); says that the  size  is  1
    ASSERT_EVENTS_PrmIdAdded(0, id);  says the event has the param ID specified by id
  * ------------------------------------------------------------------------------------------------------
  * line 59,  print out REQUIREMENT ID PDB-002:  
    <img width="752" height="79" alt="image" src="https://github.com/user-attachments/assets/87faabb2-021b-41bd-8a88-181932fe8093" />
      * line 63 invoke_to_getPrm()   defined in PrmDbTesterBase  found in /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut/F-Prime/Svc/PrmDb/PrmDbTesterBase.cpp
         <img width="532" height="318" alt="image" src="https://github.com/user-attachments/assets/30a13c55-2a39-4116-946d-aed6cfee8245" />
         * calls m_to_getPrm([portNum].invoke(id,  val); to get the parameter from the port connected to getPrm
         * this call basically retrieves the parameter with the given  param  ID  (id=0x21)  and  puts  it  into pBuff
         * line 65, then  we pBuff.deserializeTo(testVal);  // which  puts the contents  of pBuff (which  was retrived from the param database  over the  port and  puts  the value into the variable, testVal.  Note the param ID is still 0x21, and the new value of testVal is 0x10 
      * line 70, update the value to 0x15;  
      * line  73  pBuff.serializeFrom(val), but the value of val, which is currently 0x15 into pBuf.
      * line 79, invoke_to_setPrm(0, id,  pBuff)   defined in PrmDbTesterBase  found in /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut/F-Prime/Svc/PrmDb/PrmDbTesterBase.cpp
        *  which sends the prm to the param database, then  dispatches the message
        * in this case,  it puts the value 0x15 into pBuf (line 73 ,  then calls line 79 invoke_to_setPrm(0, id, pBuff) where param  id is 0x21, and pBuf contains the  serialized value  of 0x15, and  puts the value into the param database

* Leonardo: /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/leonardo-for-crc-prmDb-issue-4270-reference/leonardo-fsw/Svc/PrmDb/test/ut
  * GTestBase.cpp contains;
    * assertEvents_PrmFileBadCrc_size 
      * GTestBase.hpp:91:#define ASSERT_EVENTS_PrmFileBadCrc_SIZE(size) 
    * assertEvents_PrmFileBadCrc
      * GTestBase.hpp:94:#define ASSERT_EVENTS_PrmFileBadCrc(index, _read, _comp) 

* Need to figure out what new methods that I added to PrmDbImpl.cpp
  * computeCrc() -  which computes a CRC given a buffera and a size
  * line 133: void PrmDbImpl::PRM_SAVE_FILE_cmdHandler(FwOpcodeType opCode, U32 cmdSeq) 
    * line 283, which writes a CRC
    * paramFile is just an Os::File
    * placeholder for CRC see line 156 of PrmDbImpl.cpp, which  is written at the beginning of the file.
      * So we can just corrupt that file.
      * line 173, the param DB has a bunch of entries, but  for our purposes, we can just use the invoke_getPrm() to get the entry  corresponding to a given param ID.
        <img width="774" height="453" alt="image" src="https://github.com/user-attachments/assets/6c8de40f-195f-45f9-af41-29e2daca2785" />
      * line 282, seeks to the  beginning  of the  paramFile, compute CRC and write it to paramFile
      * QUESTION: how does param DB know where the paramFile is located?
  * line 365: PrmDbImpl::PrmLoadStatus PrmDbImpl::readParamFileImpl(const Fw::StringBase& fileName, PrmDbType dbType)   
    * which reads the fileCrc*
  * IMPORTANT!!!Look at PrmDbImpl.hpp for a list of the port and command handlers
    * readParmFileImpl(), getPrm_handler(), setPrm_handler(), updateAddPrmImpl(), PRM_SAVE_FILE_cmdHandler, PRM_LOAD_FILE_cmdHandler, etc. etc.





[CRC-UT-references.txt](https://github.com/user-attachments/files/23972813/CRC-UT-references.txt)

# How to set up vscode for building and running Unit Tests
* NOTE: This process is the configuration for vscode cmake plugin. The F' cmake system is written so it is consistent with the way vscode builds through cmake. So this is normal vscode project setup except for the presets which is F' specific and the targets which are specific to any project.   This strategy will create a launch.json file that will work for all your unit tests, so if you want to switch to another unit test, you just have to click on the debug "bug" on the orange bar
* cd /Users/coda/FPRIME-INFRA/fprime/Svc/PrmDb
* Click on the triangle with a tool in it on the leftmost panel (11th icon down)
     <img width="179" height="514" alt="image" src="https://github.com/user-attachments/assets/69d1800a-d269-41fe-91c9-5a3717492405" />
* Note, I also added the following to /Users/coda/Library/Application Support/Code/user

    "cmake.debugConfig": {
        "MIMode": "lldb"
    },
* next on the panel to the right of the leftmost panel, 
  * Click on the folded page to the right of "Configure", which will give you a drop-down list of which build types you want to do: 
    * NOTE: you won't see the 3 build types if you already selected it previously, so if you want to see the 3 build types, click on the pencil next to the build type in the line (e.g., "F' Unit Test preset") underneath "Configure" and you will see the choices. 
    * The build types are the following:
      1. release (standard flight build) (to run fsw without debug) 
      1. debug (flight build with debug symbols on) to run FSW with debug, and 
      1. debug UT (builds unit tests along with building the other things.) to run unit tests with debug

     <img width="457" height="194" alt="image" src="https://github.com/user-attachments/assets/b5351ae9-5eee-4a1b-b882-b90f15b01ffb" />
     <img width="606" height="139" alt="image" src="https://github.com/user-attachments/assets/3168f1e8-310f-4b2e-b50c-bd3ee0ca2bd7" />
     <img width="405" height="670" alt="image" src="https://github.com/user-attachments/assets/0a19e260-9b07-4c8a-8bd8-12f8a2966d63" />

* If you want to build unit test, then go to the "[Targets in Preset]" under "Build" and click edit (looks like a pencil) on it, it will allow you to select a target. Type your target, in our current assignment we are working on CRC for PrmDB, so we search for Svc_PrmDb in the entry box and select Svc_PrmDb_ut_exe (if you are trying to test Os, select Os_ut_exe)
     <img width="265" height="60" alt="image" src="https://github.com/user-attachments/assets/f4beb5ff-79af-4577-961b-66e7aae1ca9c" />
     <img width="616" height="396" alt="image" src="https://github.com/user-attachments/assets/7a8f1282-472f-4d46-9bcc-fc0a9bcaef16" />
     <img width="408" height="72" alt="image" src="https://github.com/user-attachments/assets/6958d89a-d17a-43f3-8013-df5828582471" />
* If you click the symbol (looks like a box with dots in it with an arrow pointing down) next to "Build", the it will do a "build all" 
  * If it complains, it could be because it can't cmake, so you can add it to your /Users/coda/Library/Application Support/Code/user
/settings.json file and put the following line:

        "cmake.cmakePath": "/Users/coda/FPRIME-INFRA/fprime/fprime-venv/bin/cmake"

     <img width="399" height="77" alt="image" src="https://github.com/user-attachments/assets/eaaec719-8b73-48b8-b38e-641f100df956" />
* Next either click 'Build" in one of the two places:
  * the orange bar on the bottom 
     <img width="408" height="29" alt="image" src="https://github.com/user-attachments/assets/f4a34d0e-d1cd-4718-936f-1b16469ffc41" />
  * the build icon to the right of the "Build", which is after the "Configure", which looks like a box of dots with an arrow pointing down into it
     <img width="408" height="70" alt="image" src="https://github.com/user-attachments/assets/f0a923cf-da8f-4def-8209-8e02e772dccc" />
* Next hit the bug to the right of "Build" on the orange bar,  which will prompt you to enter the Unit test that you want to debug and type in Svc_PrmDb_ut_exe in the selection box
     <img width="385" height="26" alt="image" src="https://github.com/user-attachments/assets/1eb88a17-f24c-4e83-aca0-bafd50bf5ee5" />
     <img width="614" height="213" alt="image" src="https://github.com/user-attachments/assets/a00a94f0-096d-40fc-bda9-2eae3e0ad120" />




# Miscellaneous Unit Test Info and References that May or May not be useful
#-----------------------------------------------------------------------
* IMPORTANT!!! We don't need to make our own launch.json file since the process above in XXX creates the launch.json for us!!!
* IMPORTANT!!! When I was trying to run the debugger for the unit testing, it was complaining about GDB not having a certificate.  But this may be a moot   point? since we use lldb  on MacOs?
  * Unexpected GDB output from command "-exec-run". Unable to find Mach task port for process-id 23919: (os/kern) failure (0x5). (please check gdb is codesigned - see taskgated(8)) 
    <img width="1239" height="539" alt="image" src="https://github.com/user-attachments/assets/3a7ca401-6d5a-4e96-a0be-638c8689d239" />

* so I had to talk to 4-HELP, who pointed me to [
](https://sourceware.org/gdb/wiki/PermissionsDarwin)  see discussion in Teams. https://teams.microsoft.com/l/chat/19:a7bb05e6-8d74-44a6-bc9f-9577768b8415_e78a8c60-3f5c-4de1-aa6f-c47ccaae83cb@unq.gbl.spaces/conversations?context=%7B%22contextType%22%3A%22chat%22%7D

* Also look here for some vscode FPP Troubleshooting https://github.com/fprime-community/vscode-fpp
* [fprime unit-testing in vscode](https://www.google.com/search?q=debug+vscode+fprime+unit+test+example&sca_esv=59cc2cc6caa4e678&rlz=1C5GCCM_en&sxsrf=AE3TifOp1VL5D9AUvW0nJTHUXA2BNL0PUQ%3A1765153349734&ei=RRo2abrNLNPbkPIP_MOr8Ak&oq=debug+vscode+fprime+unit+test&gs_lp=Egxnd3Mtd2l6LXNlcnAiHWRlYnVnIHZzY29kZSBmcHJpbWUgdW5pdCB0ZXN0KgIIAjIHECEYChigATIHECEYChigATIHECEYChigATIHECEYChigATIHECEYChigAUi6aVDIJVjwLnACeAGQAQCYAVWgAZwFqgEBObgBAcgBAPgBAZgCC6ACwQXCAgoQABhHGNYEGLADwgIHECMYsAIYJ8ICBRAAGO8FwgIIEAAYiQUYogSYAwCIBgGQBgiSBwIxMaAHyB-yBwE5uAe2BcIHBTEuNy4zyAcWgAgB&sclient=gws-wiz-serp)
* [Intellisense in vscode](https://github.com/nasa/fprime/discussions/2807)
* https://github.jpl.nasa.gov/FPRIME/fprime-sw/blob/devel/docs/Tutorials/GettingStarted/Tutorial.md8 https://www.google.com/search?q=how+to+debug+testmain+vscode+unit+test+fprime&sca_esv=59cc2cc6caa4e678&rlz=1C5GCCM_en&sxsrf=AE3TifM7lXKYuCcvVgaeuNufQjIrkPQ5JQ%3A1765154466900&ei=oh42adbVNrzOkPIPmPWt-QQ&ved=0ahUKEwjWruTn4KyRAxU8J0QIHZh6K08Q4dUDCBE&uact=5&oq=how+to+debug+testmain+vscode+unit+test+fprime&gs_lp=Egxnd3Mtd2l6LXNlcnAiLWhvdyB0byBkZWJ1ZyB0ZXN0bWFpbiB2c2NvZGUgdW5pdCB0ZXN0IGZwcmltZTIHECMYsAIYJzIFEAAY7wUyBRAAGO8FMggQABiJBRiiBDIIEAAYiQUYogRIl6YBUNogWMJ-cAF4AZABAJgBdKAB7AyqAQQyMC4xuAEDyAEA-AEBmAIWoAK6DcICChAAGEcY1gQYsAPCAggQABiABBiiBJgDAIgGAZAGCJIHBDIxLjGgB46HAbIHBDIwLjG4B7MNwgcGMC4yMS4xyAcygAgB&sclient=gws-wiz-serp
*  NOTE: when implementing computeCrc on line 134 of PrmDbImpl.cpp, I didn't know what types to set things to, so then I looked at Svc/CmdSequencer/FPrimeSequence.cpp, line 25 update() for an example of how they did their CRC
* Why is mine built for Darwin instead of linux????
* runNominalLoadFile() calls runNominalSaveFile(), which calls runNominalSaveFile() which calls runNominalPopulate() in PrmDbTester.cpp.
  * Added print statement in runNominalPopulate() and confirmed it gets to the end
  * Added another print statement to the end of runNominalSaveFile() to see what happens.
* Log  files: /Users/coda/OneDrive - JPL/one-drive-SRL/FPRIME-INFRA/crc-prmDb/fprime/build-fprime-automatic-native-ut/Testing/Temporary


* Look at other F' components with CRC's
  *  IMPORTANT!!  cmp is an instance of the FpySequencer Class.
    FpySequencerTester ::FpySequencerTester()
    : FpySequencerGTestBase("FpySequencerTester", FpySequencerTester::MAX_HISTORY_SIZE),
      cmp("FpySequencer"),
      component(cmp) {
    this->connectPorts();
    this->initComponents();
    clearSeq();
}

#-----------------------------------------------------------------------

# How to  Compile and Run for higher level Unit tests
* Example:
  * cd fprime/Os/Stub
  * fprime-util gennerate --ut (NOTE: It said it already exists.)

    (fprime-venv) MT-207201:Stub coda$ fprime-util generate --ut
    [ERROR] /Users/coda/fprime-crc-prmDb-LOCAL-dev2/crc-prmDb/fprime/build-fprime-automatic-native-ut already exists.

  * fprime-util build --ut
  * fprime-util checkOs_
* Important, if we do unit test using vscode, when we search for the "Targets in Preset", we can search for Os_ut_exe


#-----------------------------------------------------------------------
# Run all Unit tests and integration tests across several systems.
[Contributing Guidelines](https://github.com/nasa/fprime/blob/devel/CONTRIBUTING.md)
* fprime-util purge
* fprime-util generate --ut  (NOTE: that I did not use the clang-tidy option since it was problematic)
* fprime-util build --all --ut
* fprime-util check --all

# Run formatter
```
cd Svc/PrmDb
fprime-util format -d .
git add -u .
git commit -m "lsdkfjdlj message"
git push
```

# then do a pull request
<img width="788" height="1301" alt="image" src="https://github.com/user-attachments/assets/e215561f-03c2-4044-964b-946476d472b4" />



