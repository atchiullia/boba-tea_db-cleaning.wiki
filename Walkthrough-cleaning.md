# Welcome to the boba-tea_db-cleaning wiki!

This wiki is a self guide/reminder/something to get me documenting my Data Cleaning practices.

I started this documentation on Kaggle, but my images weren't showing, and I need something very detailed to have as a guide for my own good. 

***

Imagine you are a data analyst working for a marketing agency based in San Francisco. The marketing agency wants to contact local boba tea shops to inquire about a potential collaboration for a new marketing campaign. The agency plans to visit the **top-rated shops within a 10-mile radius of the center of their target area**. To assist with planning, the agency asks your team to review external data related to **ratings and locations of boba tea shops in San Francisco**. One of your teammates has created a spreadsheet from an online source. However, the data is not in the greatest shape.

* Identify the top-rated shops
* See the ratings and locations of boba tea shops in San Francisco

Extra infos:

![image](https://user-images.githubusercontent.com/112827119/188331938-4bdf2a5c-d362-4b56-bc76-aaed660bcc85.png)

***

## **Setting up the spreadsheet**

### Steps:
1. open the dataset on Excel;

![image](https://user-images.githubusercontent.com/112827119/188331602-0f156559-546d-4a7c-8a91-06da1627ea7f.png)

2. select all the cells and double-click to resize the columns.

![image](https://user-images.githubusercontent.com/112827119/188331820-7ea4d8c7-b941-40d4-b621-a79bdb24e280.png)

***

## **Start of the data cleaning process**

### Step 1: Clean the duplicates

The process: Select all the spreadsheet > Data > Remove Duplicates

![image](https://user-images.githubusercontent.com/112827119/188332140-3c792493-745f-4692-8e40-a6b5da1a2bd4.png)

Select All + My data has headers > OK

![image](https://user-images.githubusercontent.com/112827119/188332112-d1aac127-d65d-4b7c-b14d-70a4f7c156a6.png)

2 duplicates were found

![image](https://user-images.githubusercontent.com/112827119/188332212-a5932849-51ca-47a7-b04c-512885c45cee.png)

### Red Flag: There's still duplicates

The information is the same, but since the rating is different, Excel let it pass. This is a huge red flag because it means there's still duplicate data on the dataset.

![image](https://user-images.githubusercontent.com/112827119/188332309-bf86f9ee-1e19-4d47-8327-682bb562fa47.png)

### Solution used:

I've selected columns A (ID) and B (Name). 
_The reason is that the ID number shouldn't be repeated or used on another store._
And applied the Conditional Formatting > Highlight Cells Rules > Duplicate Values to search for more duplicates that could skew up the data.

![image](https://user-images.githubusercontent.com/112827119/188332695-f4a6e705-3240-41b2-ad3e-1aa3f589ec52.png)
![image](https://user-images.githubusercontent.com/112827119/188332926-0de069b8-a302-498b-a44c-9d145b2da906.png)


I've looked through my entire dataset and this was the only duplicate left. But how can I know which one has usable data? 
Well, I kept in mind that the Yelp rate goes from 0 to 5 (this information is available on the table "Extra Infos" at the beginning of the document).
So, row 8 can be deleted since the information is the same and the rating is invalid.

![image](https://user-images.githubusercontent.com/112827119/188332980-1de60659-f029-493f-be58-15740d98ba93.png)


### End of Step 1: Clean the duplicates

***

### Step 2: Check the ratings

I could use the highlight cells process, but since the dataset has +600 rows and I don't want to scroll down to hunt the wrong ratings/bad data, I'll use Filters instead. 

So, to do that, I've selected the 1st row > Data > Filter.

![image](https://user-images.githubusercontent.com/112827119/188333539-8128dcfe-52e7-4463-8d3e-e78e0e0dfc88.png)


Now I can go to column C, open the Filter window (_by clicking on the down arrow_) and select only the values that are bigger than 5.

![image](https://user-images.githubusercontent.com/112827119/188334087-92489183-98e4-4aa9-9ac6-7129af2c7c3b.png)


I can delete these rows:

![image](https://user-images.githubusercontent.com/112827119/188334165-338d912a-e1a8-4c43-8f88-cff32090a639.png)


Just to double-check if there isn't more rows with the wrong rating, I used the COUNTIF function, and it returned 0, so we're good to go. 
(_C:C is the whole column C being checked; "> 5" is to return if there's a value bigger than 5_)

![image](https://user-images.githubusercontent.com/112827119/188334494-de584df7-9e2d-40c0-bbed-85bae7c11245.png)

### End of Step 2: Check the ratings

***

