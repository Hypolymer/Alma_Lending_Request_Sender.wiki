# Welcome to the Alma_Lending_Request_Sender wiki!

**Setup Preliminary Tasks:**

- [Setting up your SRU Lookup in Alma](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Setting-up-your-SRU-Lookup)
- [Get Your Alma BIBs Key](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Bibs-API-Key)
- [Get Your Alma Users API Key](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key)

**Addon Installation:**

- Download the Server Addon [zip folder](https://github.com/Hypolymer/Alma_Lending_Request_Sender/archive/refs/heads/main.zip).  Extract the .zip folder from inside the downloaded folder.
- Update the ([pseudopatron_crosswalk.txt](https://github.com/Hypolymer/Alma_Lending_Request_Sender/blob/main/pseudopatron_crosswalk.txt)) file to create your Borrowing Institution, Alma pseudopatron username, and Alma Pickup Location code. You can list multiple OCLC Symbols, pseudopatron names, and Alma Pickup Location code if you have have multiple pseudopatron accounts.  If you only use one pseudopatron account for all Borrowing Institutions, only use one line with 'ALL_LIBRARIES' as the Borrowing Instituion name (example: ALL_LIBRARIES,pseudopatron_account,GENMN)
- Install the Server Addon through the ILLiad Customization Manager
- Update the Server Addon's configuration values through the Customization Manager (this can also be done directly in the [config.xml](https://github.com/Hypolymer/Alma_Lending_Request_Sender/blob/main/config.xml) file)

**Further Addon Configuration:**

- Exclude specific library locations for holds through the [excluded_locations.txt](https://github.com/Hypolymer/Alma_Lending_Request_Sender/blob/main/excluded_locations.txt) file
- Route to specific queues for particular Alma API errors through the [error_routing.txt](https://github.com/Hypolymer/Alma_Lending_Request_Sender/blob/main/error_routing.txt) file
- Route to specific queues for particular process_type values that come back from the BIBs API Lookup through the [process_type_router.txt](https://github.com/Hypolymer/Alma_Lending_Request_Sender/blob/main/process_type_router.txt) file

**Troubleshooting Tips:**

- [Troubleshooting the Addon](https://github.com/Hypolymer/Alma_Lending_Request_Sender/wiki/Troubleshooting-the-Addon) GitHub wiki page
- [Create User Request Errors](https://developers.exlibrisgroup.com/alma/apis/docs/users/UE9TVCAvYWxtYXdzL3YxL3VzZXJzL3t1c2VyX2lkfS9yZXF1ZXN0cw==/) from Ex Libris
- [Create User Resource Sharing Request Errors](https://developers.exlibrisgroup.com/alma/apis/docs/users/UE9TVCAvYWxtYXdzL3YxL3VzZXJzL3t1c2VyX2lkfS9yZXNvdXJjZS1zaGFyaW5nLXJlcXVlc3Rz/) from Ex Libris