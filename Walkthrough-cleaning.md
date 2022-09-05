# Welcome to the boba-tea_db-cleaning wiki!

This wiki is a self guide/reminder/something to get me documenting my Data Cleaning practices.

I started this documentation on Kaggle, but my images weren't showing, and I need something very detailed to have as a guide for my own good. 

***
I'll be cleaning the data from the following challenge, present on [Google Data Analytics Professional Certificate](https://www.coursera.org/professional-certificates/google-data-analytics).

Imagine you are a data analyst working for a marketing agency based in San Francisco. The marketing agency wants to contact local boba tea shops to inquire about a potential collaboration for a new marketing campaign. The agency plans to visit the **top-rated shops within a 10-mile radius of the center of their target area**. To assist with planning, the agency asks your team to review external data related to **ratings and locations of boba tea shops in San Francisco**. One of your teammates has created a spreadsheet from an online source. However, the data is not in the greatest shape.

## Extra infos:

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

### Step 3: Search for blanks

Well, to search for blanks I have a little trick that help me to save a lot of time, and live a scroll-free life.
Since I have the Filter option activated, I searched through the columns filter to see if there was the "(Blanks)" option. And I happened that the column D (Address) has it.

![image](https://user-images.githubusercontent.com/112827119/188335928-ea652eb1-cd94-4de4-8740-59d4c58d906c.png)

### Extra (trying to save blank data)

Here I thought a couple of things out of order, so try to follow up (_if you can_): "hmm, let me see if I can fill them with similar data, this way I won't have to discard it."; "I'll check if the addresses match, so I can fill the blanks"; something like that. This part is out of script, and it was just me being extra, you can skip if you want to.

1. I've highlighted the blanks after filtering them;

![image](https://user-images.githubusercontent.com/112827119/188336302-6bbf4fb4-3216-45e7-a164-907180d10ad4.png)

2. Cleared the filter and used Sort A to Z on column E (City);

![image](https://user-images.githubusercontent.com/112827119/188336519-39d91e49-2f7f-4425-afa3-7aef9185a630.png)

3. Now that my data is alphabetic order according to city, I'll use Conditional Formatting > Highlight Cells Rules > Duplicate Values on column F (lat-long) to verify if there are similar addresses that can help me fill the blanks. 

![image](https://user-images.githubusercontent.com/112827119/188336630-7176b37b-3e30-4cad-b437-32e9478b9b2b.png)

4. Filtered by color to see if there were matches, but it didn't.

![image](https://user-images.githubusercontent.com/112827119/188336926-cb7dbede-dbc2-4a52-8f4a-4bba894a0194.png)

### End of Extra (trying to save blank data)

5. So I had to delete the rows, because there was no way of saving them. F

![image](https://user-images.githubusercontent.com/112827119/188337033-5dad8547-fd4d-446f-b62a-323814049de2.png)

### End of Step 3: Search for blanks

***

### Step 4: Typos control

While I was trying to save the data from deletion, I saw that there were typos on the dataset, so I'll clean it.

Again I've checked the data through the Filters, and found how it was represented. The problem was the accent.

![image](https://user-images.githubusercontent.com/112827119/188337635-02baeed0-7482-4f47-b08a-8e9ca548332c.png)

To solve it I copied the word with the issues, "cafÃ©", and pressed CTRL+F to open Find and Replace, after that I pasted the word and clicked Find All. There was 6 errors. 

![image](https://user-images.githubusercontent.com/112827119/188337790-9f0817c3-76fb-467e-9334-fe03dc0b5780.png)

Then, I observed that the issue was with the word "é", so I replaced the typo "Ã©" for the word "e", fixing all the issues at once.

![image](https://user-images.githubusercontent.com/112827119/188338127-cd438a06-f80d-458f-aba1-ca8fc38fa881.png)
### End of Step 4: Typos control

***
### Step 5: I don't need extra Space!

Time to get rid of these extra spaces that can get in the way of the analysis. Lesssgo!

![image](https://user-images.githubusercontent.com/112827119/188338317-37f469f5-f262-43dc-b9a0-de5421fa7fcc.png)

Inserted a new column to put the clean data.

![image](https://user-images.githubusercontent.com/112827119/188338388-f4b87128-6243-4bd7-a37e-8121281e3e32.png)

Named the column as "city_trimmed" to distinguish from the previous one. Also, used the TRIM function to clean the extra spaces

![image](https://user-images.githubusercontent.com/112827119/188338620-cbd3c813-e042-4840-b600-ffe4f7c84a2c.png)

Copied the results of the "city_trimmed" then used Paste Option Values

![image](https://user-images.githubusercontent.com/112827119/188339005-368e4f15-28f6-40a3-9c53-6249c5add58b.png)

After that, deleted the "city_trimmed" column. The spreadsheet now looks like this:

![image](https://user-images.githubusercontent.com/112827119/188339064-c71287c9-a6f4-42e4-8057-657afb4e38b8.png)

### End of Step 5: I don't need extra Space!


***

### Step 6: Splitting Lat-Long

Using the TEXTSPLIT function, divided the columns into two.

![image](https://user-images.githubusercontent.com/112827119/188349336-42496e71-621b-4aff-8ae9-59072e3fda26.png)

And now it's just repeat the Copy + Paste Option Values to replace the old data.

The longitude should be negative, so I tried to multiply for -1, but it messed up the original longitude. Keeping that in mind, I had to opt to use a little "gambiarra" by creating a new column with "-" and using the CONCATENATE function to get what I wanted.

![image](https://user-images.githubusercontent.com/112827119/188352181-54aabd7b-7a99-42d1-b966-72ec51b7ab5b.png)

After another Copy + Paste Option Values to replace the old data, the data set ended up looking like this:

![image](https://user-images.githubusercontent.com/112827119/188353363-f2b069cc-3655-43c4-99ae-5c608d38d232.png)

## **End of the data cleaning process**

## Before and After

![image](https://user-images.githubusercontent.com/112827119/188353661-9e1f5139-f142-4f53-886c-711bcbdf74a4.png)

![image](https://user-images.githubusercontent.com/112827119/188353602-140bf985-e5e5-4a2a-926e-5a549a94aee6.png)
