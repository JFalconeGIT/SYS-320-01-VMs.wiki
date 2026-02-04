# Windows Apache Logs Steps:

1. Install XAMPP and select the following: 
> * UAC warning = OK
> * Select components: select Apache + MySQL + PHP + phpMyAdmin only
> * Some Next’s to Finish install (also allow access, if asks)
<img width="537" height="387" alt="{FE7104C9-0C2C-4239-A516-D2E1BEBE11C0}" src="https://github.com/user-attachments/assets/7a130c5f-3a8b-4e0b-a2c8-c550dc539ba7" />

2. Start the XAMPP control panel

3. Click on start buttons for Apache and MySQL
> * When/If asked, allow both services through firewall in Private & Public networks
<img width="684" height="259" alt="{32749323-1255-49B8-88C8-03A8AEBE48D6}" src="https://github.com/user-attachments/assets/e5639bbb-2c71-446c-803d-b64780b13592" />
<img width="550" height="393" alt="{18A71F38-95C1-4BF4-BFEA-8FE39B132414}" src="https://github.com/user-attachments/assets/c8e51f36-8ce3-4231-b747-b28cffebad3b" />

4. Open a browser and type `http://localhost`
> * This should open to the XAMPP default page 
<img width="1052" height="632" alt="{EE669CA3-7306-4998-A28B-61709705E64F}" src="https://github.com/user-attachments/assets/1dda74f9-11c8-42b7-a710-5037c9bc1756" />

5. Navigate to the folder `C:\xampp\htdocs` (default XAMPP files are located here) 
<img width="695" height="318" alt="{2FA547C2-D395-48C9-BCB4-20915C03FE10}" src="https://github.com/user-attachments/assets/8d9bbc09-bb5a-4f23-aada-5c39e093e35c" />

6. Delete the files that are under `C:\xampp\htdocs`
<img width="701" height="166" alt="{122E2C30-B67D-457F-8FC5-329BDB09EB19}" src="https://github.com/user-attachments/assets/22e1bea8-4f39-4551-8456-3969d2c91c06" />

7. Create a file called **"index.html"** 
> * check the option "File name extensions" on file explorer
<img width="808" height="153" alt="{58BFD98D-468F-4AE5-9CE0-E6740D12D7A5}" src="https://github.com/user-attachments/assets/9d7b9a03-09a8-4084-abbd-683491019ff6" />
<img width="806" height="126" alt="{AA213869-7204-4C23-9F39-9B424AD12781}" src="https://github.com/user-attachments/assets/5640ebda-7526-4300-adea-1b6bf94bac97" />

8. Add the following content to the file: 
<img width="772" height="529" alt="{24C291AF-4DF7-4D30-A7C4-C47CDBDAF287}" src="https://github.com/user-attachments/assets/62d3d1e5-db22-4751-93e6-d2aa4417fa6f" />

9. Add page1, 2, and 3 accordingly. Also be sure to have a link back to the main page. Below is an example of page1.html:
<img width="1052" height="106" alt="{62F66643-2272-4C6F-99D8-44067778CB52}" src="https://github.com/user-attachments/assets/58655197-fefc-47ed-831f-f4f05e98c949" />
<img width="183" height="97" alt="{CE8B5A7A-D928-4B28-91E7-8A5D395B2310}" src="https://github.com/user-attachments/assets/7c3b3966-64e0-46d6-8903-fa8bcf3cf687" />

10. Get IP address with `ipconfig` from the cmd or PS
<img width="471" height="111" alt="{DB422F40-45D5-455B-860B-8A440A1DC74A}" src="https://github.com/user-attachments/assets/b249b50f-5461-4981-b72d-708808fe7b44" />

11. Access webpage through the web browser. Make sure to visit every link and every page at least once. 
<img width="771" height="240" alt="{B83E89DA-E3CB-4599-B1B7-22B07B6AB99D}" src="https://github.com/user-attachments/assets/30a677a2-ba09-4f06-b13b-4a72b41fcef1" />

12. Create some not found logs by accessing to a page that does not exist (Do that at least 5 times):
<img width="1059" height="226" alt="{E2CF5A10-211C-4881-86C0-E3B1BE4C6E7C}" src="https://github.com/user-attachments/assets/8095f92f-07e9-4292-9701-569847d49e39" />

13. Ask a friend in the lab to access to your IP address (or use your ubuntu VM) to create 5 (minimum) 404s (not founds) from another IP address
<img width="795" height="174" alt="{7F7B10F7-C2E5-46EE-A386-89D760424353}" src="https://github.com/user-attachments/assets/658d8c64-a36c-496c-931e-d6b8fb22038f" />

***

# Inspecting Apache Logs Steps: 

1. Start your Windows PowerShell ISE as Administrator and navigate to the apache logs folder of your XAMPP from blue part of your PowerShell ISE

2. The following screenshot shows all apache logs of XAMPP being listed through PowerShell: 
<img width="862" height="505" alt="{223E2236-5818-46D2-B228-860D48CB2107}" src="https://github.com/user-attachments/assets/0b223e2a-7961-4c58-b496-3c3af79f76e3" />

3. The following screenshot shows all the apache logs that returned 200 HTTP code for the client: 
<img width="866" height="524" alt="{F397D1BB-E72D-4A61-B09F-F2C7767CEFB0}" src="https://github.com/user-attachments/assets/d489c4f0-a39f-492a-b791-48b363fb873b" />

4. Looking at the example commands above and doing some research, complete the following deliverables.

***

# Deliverables: 

1. 
<img width="771" height="240" alt="image" src="https://github.com/user-attachments/assets/39ed6d2e-8a71-444f-ac7b-eacaaf8be4bc" />

2. List only last 5 apache logs of XAMPP:
<img width="867" height="250" alt="{A9303575-B85D-4CC1-9118-C20315D3C391}" src="https://github.com/user-attachments/assets/24c0d9c8-a4b4-48ef-9f9f-de66e5942b9c" />

3. Display only logs that contain 404 (Not Found) or 400 (Bad Request):
<img width="871" height="491" alt="{5B08C461-96CC-42C2-B2D4-778A5C850E3F}" src="https://github.com/user-attachments/assets/fba99763-07bf-4cc6-a56f-f5b251c0bdd0" />

4. Display only logs that does NOT contain 200 (OK): 
<img width="874" height="520" alt="{6B40A3C4-7116-4ED3-854C-E0093ACDCAEE}" src="https://github.com/user-attachments/assets/f8ddf881-b3d1-430b-8012-16d950330d2b" />

5. From every file with .log extension in the directory, only get logs that contain the word 'error'. Make sure that line numbers are also listed. Here is a demonstration of what is expected:
<img width="868" height="227" alt="{E375999D-9A01-4744-9BF2-CEBE18C9EE6E}" src="https://github.com/user-attachments/assets/86209ddb-be6a-485a-9f5c-ed8c3092bd09" />

6. Display only IP addresses for 404 (Not Found) records. Like this:
<img width="435" height="215" alt="{4171E1A6-9D79-4FB4-9B55-3A9B098E84C9}" src="https://github.com/user-attachments/assets/1d885832-6c3c-4bb5-a84d-9fc874118e35" />

7. Count $ips from Deliverable 6:
<img width="707" height="405" alt="{7454E14F-3C7E-4026-AAEA-A5B7F8132937}" src="https://github.com/user-attachments/assets/bac63e30-b2c3-4699-8393-0d0e2e35e86c" />
