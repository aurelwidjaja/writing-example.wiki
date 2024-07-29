# Welcome
This page is created to give step-by-step guidance on creating a Wiki page in Github for dummies using Markdown. Let's learn it together and master it in a very simple way!

## Table of Contents
1. [Prerequisite](#prerequisite)
2. [Creating Wiki Page](#creating-wiki-page)
   * [Adding Images](#adding-images)
   * [Adding Table](#adding-images)
   * [Adding Table of Contents](#adding-table-of-contents)

## Prerequisite
To create a Wiki page, you will need to have a **Github account** and a **repository** being ready. Here are the steps to create one:
1. To start, create a Github account of your own by registering via email. 
2. After your account is successfully made, login with your registered email and password, you will be directed to the home page.
3. Create a new repository by clicking the "+" button > "New Repository". Fill in the name of the repository that you like and submit. Make sure you set the repository as "Public" if you are using a free account.
4. Your new repository has been successfully created.

## Creating Wiki Page
1. To create a new Wiki page, click the "Wiki" menu on the navigation bar at the top.
2. Click on "Create New Page" and you will be directed to the editing mode.
3. The section "Write" is the place where you can work on the creation of the page. The section "Preview" will show you the expected result. You can start writing in the provided box.
4. Click on the "Save Page" to submit your work. 

Note: Going back and forth between the "Write" and "Preview" tab won't affect the previously published page; the "Preview" tab will just be updated according to the changes that you temporarily made under the "Write" tab. Your work will not be published unless you click on the "Save Page".

***

### Adding Images
There are two ways of adding images: (1) drag and drop, and (2) using repository.

**1. Drag and drop method**
* Simply drag and drop the desired images to the description box.
* Github will automatically upload the file and written it in HTML as shown below:
> <img width="1082" alt="Example" src="https://github.com/user-attachments/assets/3ad4addc-6a53-47c8-9608-898c20203c98">

* You can change the alt text by changing the value in _alt=""_ and adjust the size by changing the number in the _img width=""_.

**2. Using repository**
* Go to the "Code" menu and upload the desired file to the repository. Click "Commit changes" to submit the entry.
* Copy the url and go back to the "Wiki" menu.
* Click on the image icon and paste the copied url in the image url box. Enter the alt text description if necessary.
* Github will automatically insert the Markdown syntax as shown below:`
> <img width="978" alt="Sample 2" src="https://github.com/user-attachments/assets/96397732-75be-48f5-8618-f6308cef34d2">

***

### Adding Table
To add table, you will need to use below Markdown syntax as there is no automatic table creation like in other text editor:
> <img width="351" alt="Screenshot 2024-07-29 at 13 09 56" src="https://github.com/user-attachments/assets/a9f9a2a6-f311-4896-9849-a1b04ed1f6e7">

* The first line indicate the header of the table. The second line is the separator of the header and content, do not forget this part as it also indicates that this syntax is for creating table. The third line is the content of the table. Imagine that all these lines is a table itself. 
* Adjust the column accordingly; if there are only two columns, simply delete the " col3 |" and anything below it. For example:
> <img width="231" alt="Screenshot 2024-07-29 at 13 24 45" src="https://github.com/user-attachments/assets/921e8e65-7f11-4119-b7a9-3b331f9ece6b">
* Change the text inside to your desired content. The table will also be automatically formatted as shown below:
<img width="332" alt="Screenshot 2024-07-29 at 13 32 45" src="https://github.com/user-attachments/assets/db29dc77-beb6-4a2f-8444-66ddd1c13f69">

| No. | Full Name | Nickname | Age |
--- | --- | --- | ---
| 1 | Jonathan Smith | John | 30 |
| 2 | Jennifer Lopez| Jennifer | 30 |
| 3 | Cynthia Kim | Cynthia | 31 |
| 4 | Edward Cullen | Edward | 28 |
| 5 | Harry Li | Harry | 32 |

***

### Adding Table of Contents
To add table of content, use this syntax:

> <img width="384" alt="Screenshot 2024-07-29 at 13 35 33" src="https://github.com/user-attachments/assets/809fc108-c845-4abc-a773-4fe17d48e4c9">

* Fill in the [ ] bracket with the title of your header.
* Fill in the ( ) bracket with the fragment identifier to indicate the specific section in the page.
   * You can simply identify this by taking the last part from the url of the section. For example, the section "[Adding Table of Contents]" has the url of https://github.com/aurelwidjaja/writing-example/wiki/Wiki-Page-101/_edit#adding-table-of-contents 
   * Take the last part starting from the hashtag symbol, which is "(#adding-table-of-contents)"
* Do not forget that the fragment identifier needs to be separated with "-" (dash) as seen as below: 
> <img width="520" alt="Screenshot 2024-07-29 at 13 56 06" src="https://github.com/user-attachments/assets/32f75894-dced-4baf-9521-726034442fdf">











