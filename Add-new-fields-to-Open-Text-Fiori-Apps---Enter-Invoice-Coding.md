# Enhance Open Text Fiori App - Enter Invoice Coding.
Display following fields in Fiori in the Coding /Approval screen: Debit/Credit, GL Account, Cost Center & WBS Element
![image](https://user-images.githubusercontent.com/12990241/211434492-aebc96a4-c2cd-467d-a0f9-02d807a6fbf5.png)
1. Launch Tcode /OTX/PF00_IMG
 
![image](https://user-images.githubusercontent.com/12990241/211434958-b9d63788-92ed-4cec-a0b3-fc02c38bb76d.png)
2. Identify the Workobject PS37_PRC_VIM_ECO (& PS37_VIM_EXPERT_CODING_FLX ) related to Fiori tile you need to customize and click Table View
![image](https://user-images.githubusercontent.com/12990241/211435693-db597427-b2b6-4eef-b6cd-05f91b2d88e9.png)
3. Select Perspective View ID
![image](https://user-images.githubusercontent.com/12990241/211436243-7f81816b-ed7e-4cbb-afea-7dcb50a7368b.png)
4. Double Click on Columns and select continue in pop-up
![image](https://user-images.githubusercontent.com/12990241/211436458-080746c5-681f-4aa3-9855-181ea3028789.png)
5. Input all the fields and save
![image](https://user-images.githubusercontent.com/12990241/211436642-59632185-f2cc-43fa-aace-fd7ae041c114.png)
6. Here is the output after adding fields:
![image](https://user-images.githubusercontent.com/12990241/211439839-bb6b1f07-e1ff-4bec-bbc3-9aa444d8884c.png)

7. Adding fields to the high-level list
![image](https://user-images.githubusercontent.com/12990241/211439574-546249d9-254b-408e-9693-dbfbd8b90f48.png)
8. Add fields here to the list
![image](https://user-images.githubusercontent.com/12990241/211624414-428ff097-d621-431d-8cf5-6a0f8670b49e.png)

9. The TR is moved but the entries are not reflecting, the issue could be another TR might have moved overwritten.
  a) Reimport same transport, if has no effect
  b). Create a brand new TR and move
![image](https://user-images.githubusercontent.com/12990241/221443281-6b8b0baf-77fe-40ee-a919-cf011c26a205.png)





