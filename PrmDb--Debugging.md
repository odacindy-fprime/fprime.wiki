# Walking through NominalSaveTest
* Current location in Prm_SAVE_FILE_cmdHandler() in File::write() from the top level call PrmDbTestFile::write()  in PrmDbTester.cpp in order to write the placeholder for the CRC (0xFFFF FFFF) on line 157 of PrmDbImpl.cpp in PrmDbImpl::PRM _SAVE_FILE_cmdHandler().
     <img width="1189" height="1112" alt="image" src="https://github.com/user-attachments/assets/182edf2e-f19b-4bf4-a919-17a7eb552ff2" />
     <img width="439" height="197" alt="image" src="https://github.com/user-attachments/assets/02035e3c-bc6b-4ea9-934c-c4cddef4663e" />
* line XXX of PrmDbImpl.cpp in PrmDbImpl::PRM _SAVE_FILE_cmdHandler().
    <img width="2009" height="1109" alt="image" src="https://github.com/user-attachments/assets/6710fcd8-41ca-4886-beb9-e2ab9310e92e" />
* Note that the PRMDB_ENTRY_DELIMETER is 0xA5.
* NOTE: things seem to be written to StaticData::data which is in Os/Stub/test/File.cpp
    <img width="1719" height="660" alt="image" src="https://github.com/user-attachments/assets/52fb4822-7343-450c-8486-663e5927f328" />
* The failure occurs for PDB-001 because of the following. In particular the EVR on line 579 of PrmDbImpl.cpp is not being produced.  This EVR is in  readParamFileImpl
    <img width="789" height="29" alt="image" src="https://github.com/user-attachments/assets/bf8d1a3b-8b39-4c8d-8328-e159217e6591" />
    <img width="792" height="317" alt="image" src="https://github.com/user-attachments/assets/e3ec6d03-8582-4259-ad2c-8168254ffa8d" />
    <img width="1063" height="631" alt="image" src="https://github.com/user-attachments/assets/4c38e509-f19f-4a63-9037-41b97c4099a5" />




# What does paramFile look like? 
* crc placeholder = 0xFFFF FFFF size = 4 bytes
* For each used database entry (see line 175 of PrmDbImpl.cpp
  * PRMDB_ENTRY_DELIMITER=0xa5  size=1 bytes
  * recordSize (param ID plus  data) size=4
  * param ID (size=4)
  * param val (size=4)
* final CRC


[prmDb-PRM_SAVE_FILE_cmdHandler-unitTest.txt](https://github.com/user-attachments/files/24065667/prmDb-PRM_SAVE_FILE_cmdHandler-unitTest.txt)


