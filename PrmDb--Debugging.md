possibly useful link? https://github.com/nasa/fprime/discussions/2807

# How to setup VScode for debugging
* Make sure the CMAKE Tools extension is installed. https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools
* Make sure CMake is installed on your system
* macOS: You do not need the full Xcode IDE (which is several gigabytes). You only need the Xcode Command Line Tools, which provide the clang compiler and lldb debugger. You can install these by running xcode-select --install in your terminal.
* C/C++ Extension: The Microsoft C/C++ extension is required for IntelliSense and the actual debugging engine.
* NOTE: I did not need a launch.json file to do the debugging


<img width="573" height="72" alt="image" src="https://github.com/user-attachments/assets/4666206f-3031-43e6-856a-5bcc28e9b19e" />

* IMPORTANT!! When you want to debug, you  need to click on the ladybug on the bottom bar. NOT the 4th icon on the left panel with the ladybug on a triangle, since that will ask you for a launch.json and ask you to click the run and debug button and complain about stuff.  So avoid that left panel debug and use the ladybug on the bottom!!!

# Walking through NominalSaveTest
* Current location in Prm_SAVE_FILE_cmdHandler() in File::write() from the top level call PrmDbTestFile::write()  in PrmDbTester.cpp in order to write the placeholder for the CRC (0xFFFF FFFF) on line 157 of PrmDbImpl.cpp in PrmDbImpl::PRM _SAVE_FILE_cmdHandler().
     <img width="1189" height="1112" alt="image" src="https://github.com/user-attachments/assets/182edf2e-f19b-4bf4-a919-17a7eb552ff2" />
     <img width="439" height="197" alt="image" src="https://github.com/user-attachments/assets/02035e3c-bc6b-4ea9-934c-c4cddef4663e" />
* line 159 of PrmDbImpl.cpp in PrmDbImpl::PRM _SAVE_FILE_cmdHandler().
    <img width="2009" height="1109" alt="image" src="https://github.com/user-attachments/assets/6710fcd8-41ca-4886-beb9-e2ab9310e92e" />
* Note that the PRMDB_ENTRY_DELIMETER is 0xA5.
* NOTE: things seem to be written to StaticData::data which is in Os/Stub/test/File.cpp
    <img width="1719" height="660" alt="image" src="https://github.com/user-attachments/assets/52fb4822-7343-450c-8486-663e5927f328" />
* The failure occurs for PDB-001 because of the following. In particular the EVR on line 579 of PrmDbImpl.cpp is not being produced probably  because there was a warning EVR  earlier followed by a return, so must  figure out where it returned and why.  I think this was because  the  CRC was being written at the end of the paramFile instead  of the beginning, because  the seek() was  not properly workinng.
    <img width="789" height="29" alt="image" src="https://github.com/user-attachments/assets/bf8d1a3b-8b39-4c8d-8328-e159217e6591" />
    <img width="792" height="317" alt="image" src="https://github.com/user-attachments/assets/e3ec6d03-8582-4259-ad2c-8168254ffa8d" />
    <img width="1063" height="631" alt="image" src="https://github.com/user-attachments/assets/4c38e509-f19f-4a63-9037-41b97c4099a5" />
* NOTE: the NominalFileSaveTest in PrmDbTestMain.cpp completes successfully, so we next go to runNominalSaveFile, which is PDB-004
* NOTE: here  is where we can see the TestFile.prm data
    <img width="928" height="1139" alt="image" src="https://github.com/user-attachments/assets/e61e936e-507c-4073-ba5e-083987793b67" />
* We are currently in PrmDbTester::PrmDbTestFile::write() where you can see that s_tester->m_io_data has the contents of the file and has the placeholder CRC, which will be soon be changed  to crc 869768403 = '0x33d79cd3'
<img width="781" height="634" alt="image" src="https://github.com/user-attachments/assets/6e76e46a-b33c-4b64-88de-ad460d7126c0" />

* the following is the paramFile.write for the placeholder crc 0xffff ffff on line 158 of PrmDbImpl::PRM_SAVE_FILE_cmdHandler()
    <img width="797" height="102" alt="image" src="https://github.com/user-attachments/assets/87eca0dd-7ae0-4a24-ace3-26cd1055474c" />

* and the following is the paramFile.write for the calculated file CRC on line 298 of PrmDbImpl::PRM_SAVE_FILE_cmdHandler()
<img width="958" height="290" alt="image" src="https://github.com/user-attachments/assets/a8c74113-9753-4270-b02a-b2abea22bc3f" />

* Start in PrmDbTester::runNominalSaveFile()
  * print out REQUIREMENT("PDB-004")
  * this->sendCmd_PRM_SAVE_FILE(0,12)
  * invoke() eventually switches on the opcode and calls compPtr->PRM_SAVE_FILE_cmdHandlerBase()  in build-fprime-automatic-native-ut/F-Prime/Svc/PrmDb where opcodes are found in in build-fprime-automatic-native-ut/F-Prime/Svc/PrmDb/PrmDbComponentAc.hpp
    <img width="1152" height="122" alt="image" src="https://github.com/user-attachments/assets/c0166afe-8c89-46fb-9b8f-626fc5f1e80b" />
  * then it calls "this->m_impl.doDispatch()" in "PrmDbTester::runNominalSaveFile()"
    * then it eventually calls "this->PRM_SAVE_FILE_cmdHandler(_opCode,m _cmdSeq)" in PrmDbComponentAc.cpp
  * now we are in PrmDbImpl::PRM_SAVE_FILE_cmdHandler()
    * paramFile.open(this->m_fileName.toChar(), OPEN_WRITE)
      * IMPORTANT!! toChar() returns this->m_buf where m_buf currently contains the filename "TestFile.prm"
      * File::open() in File.cpp located in Os/File.cpp which calls this->open() where overwrite is NO_OVERWRITE
      * calls this->m_delegate.open(filepath, requested_mode, overwrite) where requested_mode is OPEN_WRITE, filepath = "TestFile.prm" and overwirte is NO_OVERWRITE
        * inside this m_delegate.open(), we are in File.cpp located in Os/Stub/test/File.cpp in TestFile::open()
          * here we set values in StaticData::data 
             <img width="1591" height="1211" alt="image" src="https://github.com/user-attachments/assets/758610f1-f57a-4e29-9a7c-74f8b5dcddda" />
          * Note that StaticData::data.pointer = 0
      * this->m_crc = FILE::INITIAL_CRC  // where this is the File class defined in Os/File.hpp
      * now we are in File::open() 
    * now we do the CRC place holder paramFile.write() on line 158 of PrmDbImpl::PRM_SAVE_FILE_cmdHandler()
      *  stat = paramFile.write(reinterpret_cast<const U8*>(&crc), writeSize, Os::File::WaitType::WAIT);
paramFile.write() in PRM_SAVE_FILE_cmdHandler() is   File::Status File::write(const U8* buffer, FwSizeType& size, File::WaitType wait)  in File.cpp in Os/File.cpp    
         * File::write() calls this->m_delegate.write(buffer, size, wait) where this is the File class defined in Os/File.hpp
           * here is the address of "this" 0x00007ff7bfef2c20
             <img width="1224" height="501" alt="image" src="https://github.com/user-attachments/assets/533e1313-a98c-4e89-8ceb-58ea76d1f3bf" />
           * NOTE: there is an s_tester in PrmDbTester.cpp, which is set when we call setTester(), which is called when we instantiate PrmDbTester  address of s_tester 0x00007ff7bfefcbe0
<img width="713" height="437" alt="image" src="https://github.com/user-attachments/assets/20efb9f7-4892-4ec0-9249-96176b88d951" />

           * Now we are in TestFile::write() in File.cpp where we store things into StaticData::data
             * if I use the debugger and type buffer, i can see that it contains the 0xffff ffff and that the writeSize is 4.
             * and I can see that it writes the data into StaticData::data.writeResult + StaticData::data.pointer.  so in the debugger I can look at StaticData::data.writeResult and see that the placeholder CRC 0xffff ffff was written

<img width="1394" height="1187" alt="image" src="https://github.com/user-attachments/assets/f2437025-3598-4cc8-873f-0c7065022232" />

             * this is what it looks like after the write of the placeholder CRC 

<img width="799" height="731" alt="image" src="https://github.com/user-attachments/assets/958174a0-8aed-4973-9556-6edc4b96b560" />

    * Next we jump the the paramFile.write() for the file CRC on line 298 of PrmDbImpl.cpp in PRM_SAVE_FILE_cmdHandler()
      * confirmed writeSize is 4 and crc is 869768403 = '0x33d79cd3'
      * calls File::write() in File.cpp in Os/File.cpp
        * which calls this->m_delgate.write(buffer, size, wait)  where the address of this is 0x00007ff7bfef2c20, address of s_tester is same as above
        * s_tester->m_io_data has the contents of the file 
<img width="899" height="991" alt="image" src="https://github.com/user-attachments/assets/78e4f374-3840-4c56-8895-6d66a62e5f0c" />
          * which now calls this->Os::Stub::File::Test::TestFile::write(buffer, size, wait)

            * now we are in Os/Stub/test/File.cpp  TestFile::write(), where we are writing to StaticData::data
            * so here are the contents of StaticData::data after the memcpy but before the update of the StaticData::data.pointer 

<img width="906" height="1091" alt="image" src="https://github.com/user-attachments/assets/32ca524e-9743-4395-981b-29ba15dfa412" />
            *  NOTE: that the  data.pointer  should be 0 and NOT 30, otherwise, we are not writing the new CRC  to the correct location (this was why we were getting crc != fileCrc since the placeholder crc was 0xffff ffff and not the expected 0x33d79cd3
              
<img width="906" height="964" alt="image" src="https://github.com/user-attachments/assets/b7a1b736-721a-4562-b339-11e3136bcabe" />





# PrmDbTester::runNominalSaveFile
* PDB-004 The Svc::PrmDb component shall provide an interface to read parameter values 
* runNominalSaveFile is called by TEST NominalFileSaveTest completed successfully and the CRC matched 
    >>> hex(869768403)
    '0x33d79cd3'

# PrmDbTester::runNominalLoadFile
* calls runNominalSaveFile()
* PDB-001 The Svc::PrmDb component shall load parameter values from a file 
* call the following in PrmDbTester::runNominalLoadFile()
  * this->m_impl.readParamFile();  NOTE: this readParamFile() method is implemented in PrmDbImpl.cpp, line 58
  * readParamFile() calls readParamFileImpl() on line 410
* readParamFileImpl()
   * fileName = "TestFile.prm"
   * readSize for fileCrc is 4
   * <img width="1898" height="1139" alt="image" src="https://github.com/user-attachments/assets/4dc4260c-ff10-4ff7-9372-cca104331f79" />
   * We are in PrmDbTestFile::read() which calls this->Os::Stub::File::Test::TestFile::read(buffer, size, wait);
     where buffer has some contents, size is 4
     * Inside TestFile::read() in Os/Stub/test/File.cpp 
       * after the memcpy line on line 108 of File.cpp, it copies things into buffer,
   * In PrmDbImpl:readParamFileImpl() fileCrc is 0xffff ffff








# What does paramFile look like? 
* total file size is 30 bytes
  * 4 (file CRC) + first DB entry (13 bytes) + second DB entry (13 bytes)
* crc placeholder = 0xFFFF FFFF size = 4 bytes  (for the entire file)
  * final CRC, which replaces the crc placeholder above
* For each used database entry (see line 175 of PrmDbImpl.cpp  
  * First entry (13 bytes)
    * PRMDB_ENTRY_DELIMITER=0xa5  size=1 bytes
    * recordSize (param ID plus  data) size=4     
    * param ID (size=4)                          (param ID 33 = 0x21)
    * param val (size=4)                         (param val 0x15)
  * Second entry (13 bytes)
    * PRMDB_ENTRY_DELIMITER=0xa5  size=1 bytes
    * recordSize (param ID plus  data) size=4
    * param ID (size=4)                          (param ID 37 = 0x25)
    * param val (size=4)                         (param val 0x30)
NOTE: numRecords = 2


[prmDb-PRM_SAVE_FILE_cmdHandler-unitTest.txt](https://github.com/user-attachments/files/24065667/prmDb-PRM_SAVE_FILE_cmdHandler-unitTest.txt)

# PrmDbTester::runFileReadError()
* This is what the this->m_io_data looks like on the first iteration of the while loop
<img width="788" height="489" alt="image" src="https://github.com/user-attachments/assets/80948b15-3bef-45a1-9734-b74d5e801152" />
<img width="788" height="489" alt="image" src="https://github.com/user-attachments/assets/75e9fa2c-ff15-4dac-b473-38ac422bcedc" />


# Walk through readParamFileImpl() in PrmDbImpl.cpp
* line 398 read the fileCrc  from the paramFile, which is 0xffff  ffff
* line 411 readSize = 128
* line 421, readfrom paramFile into this->m_crcBuffer
* line 109 in File.pp TestFile::read() after the memcpy on line 108, buffer contains the delimiter 0xa5
* so when we return back to line 421 in PrmDbImpl.cpp, the paramFile.read() returns this->m_crcBuffer with the value of the delimiter = 0xa5
* on line 428 of PrmDbImpl.cpp, we call computeCrc and pass it readSize = 30, and the computed crc is 0.
    <img width="1790" height="1141" alt="image" src="https://github.com/user-attachments/assets/3dca72e6-0e2f-4c80-ab18-e3dc8f2e16fe" />
* note that the first time we call paramFile.read on line 421, it returns 30, the second time it returns 0, so we can jump out of the while loop on line 417 of PrmDbImpl.cpp. the reason this while loop exists is because the crc_buffer contains the param DB entries and can have several entries.  the entire paramFile consiste of the fileCrc + crc_buffer.

[prmDb-PRM_SAVE_FILE_cmdHandler-unitTest-try2.txt](https://github.com/user-attachments/files/24066213/prmDb-PRM_SAVE_FILE_cmdHandler-unitTest-try2.txt)

* Trying to understand why the second this->m_impl.readParamFile()  in PrmDbTester.cpp::runuffFileReadError() has issues when it reads the  
CRC buffer for 26 bytes (on hindsight, if I remember correctly, i think it was related to the note below, indicating that the unit test takes advantage of the s_tester->m_waits in the read() and write() methods in PrmDbTester::PrmDbTestFile to determine when to inject errors or not.  Typically it injects errors when s_tester->m_waits == 0, so therefore, sometimes we have to artificially increase m_waits to a larger number, so the error trips when we want it to trip in order to invoke the warning EVR that we are trying to trigger.
<img width="1461" height="872" alt="image" src="https://github.com/user-attachments/assets/45f7b3fe-a64e-4fb6-8084-56d7e3adf7fd" />


> [!NOTE]
> IMPORTANT!! In  readParamFileImpl (this is probably because when we do a paramFile.write(), there is a location in PrmDbTester.cpp (see line 1378 of PrmDbTester::PrmDbTestFile::write() where it checks s_tester->m_waits, which will inject an error  if m_waits == 0. There  is a similar error injection for  PrmDbTester::PrmDbTestFile::read() on line 1352.   So, it is important to set m_waits to the desired value in PrmDbTester.cpp (see examples on line 363, 421, 460, 523, 572). In some of these examples, we artificially increased the m_waits so we triggered the error at the correct paramFile.read() and/or paramFile.write() status error checks in the PrmDbImpl::readParamFileImpl() and the PrmDbImpl::PRM_SAVE_FILE_cmdHandler() methods when we check to see if the correct WARNING EVR,  this->log_WARNING_LO_PrmDbFileLoad()   or this->log_WARNING_HI_PrmFileWriteError() occurred
    * Examples:
       * this->log_WARNING_HI_PrmFileWriteError(PrmWriteError::DELIMITER, static_cast<I32>(numRecords), stat);
       * this->log_WARNING_HI_PrmFileReadError(PrmReadError::PARAMETER_VALUE, static_cast<I32>(recordNumTotal),



# File write
* starts at PRM_SAVE_FILE_cmdHandler() in PrmDbImpl.cc which calls paramFile.write() from Os::File::write() in Os/File.cpp
  * Os::File::write() calls PrmDbTester::PrmDbTestFile::write() from PrmDbTester.cpp
    * which then calls Os::Stub::File::Test::TestFile::write() located in Os/Stub/test/File.cpp
      * Then it writes to StaticData::data, and writes the data to StaticData::data.writeResult then updates  data.pointer
<img width="1183" height="218" alt="image" src="https://github.com/user-attachments/assets/7f288789-00d2-44f5-a5b2-a8e60db31c40" />

# File read
* Starts at Svc::PrmDbTester::runFileReadError()
* Svc::PrmDbImpl::readParamFile()
* Svc::PrmDbImpl::readParamFileImpl()
* Os::File::read()
* Os::File::read()
* Svc::PrmDbTester::PrmDbTestFile::read()
* Svc::PrmDbTester::PrmDbTestFile::->Os::Stub::File::Test::TestFile::read()
<img width="1080" height="218" alt="image" src="https://github.com/user-attachments/assets/27407677-1fc7-4a4f-a867-44277d88fea5" />

# Status
* Implemented adding the CRC to PrmDb param files.
* Updated existing Unit tests and added a couple more test cases https://github.com/odacindy-fprime/fprime/commit/c8e3ce3da26b4eb6ad3dafaf115b9f6900f3f237

# Question for Michael Starch
* ask what I should put  for the https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/fab7372f8f6572f82e60c856ace50279f736ac7f Topology
* here are the changes for the seek() https://github.com/nasa/fprime/compare/devel...odacindy-fprime:fprime:issue-4270-addCrcChkToPrmDb-withPrintfsAndCINDYposition
* Do I have to check something like crc_buffer, where I would need to know the size of the file, to figure out if the crc_buffer size returned is correct. So would require hooking that up into the existing system.
* What are the guidelines for updating these changes in the higher level modules, e.g., Os/File.pp, Os/Stubs/test/File.cpp
  * notice that the peek unit test was not thorough, 

Reference for questions:
* location of PrmDb CRC commits from leonardo
   * See https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commits/devel/Svc/PrmDb
   * first commit: https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/61e4772c73052368525edddb431025da7f7bcf5c
   * second commit: https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/631f4b906ce6da43ca4ddc46809932fb41f6c12b
   * third commit: https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/fab7372f8f6572f82e60c856ace50279f736ac7f
   * merge into development https://github.jpl.nasa.gov/Leonardo/leonardo-fsw/commit/e048da5d10abd984230f695a9ddcd0789b547192
* Cindy's commits for reference  (not official commits since these have a lot of  debugging, etc.)
  * branch name ([issue-4270-addCrcChkToPrmDb](https://github.com/odacindy-fprime/fprime/compare/issue-4270-addCrcChkToPrmDb)) https://github.com/odacindy-fprime/fprime/commit/95247fb85811b58f3bfac1644070ab6b77a2c503
  * branch name ([issue-4270-addCrcChkToPrmDb-withPrintfsAndCINDYposition](https://github.com/odacindy-fprime/fprime/compare/issue-4270-addCrcChkToPrmDb-withPrintfsAndCINDYposition))  https://github.com/odacindy-fprime/fprime/commit/c8e3ce3da26b4eb6ad3dafaf115b9f6900f3f237