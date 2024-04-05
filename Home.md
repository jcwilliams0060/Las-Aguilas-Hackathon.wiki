# The code for the Resume Radar Colabs Notebook is divided into 4 cells that must be run in numerical order. 
# The Cells are clearly numbered and labeled in the text box above each cell.

## Cell 1

### Simply run this cell to install all the necessary imports.

## Cell 2

### Running this cell will prompt the user to enter a list of keywords. These keywords should be relevant to what the employer is seeking in a prospective employee. Make sure to include desired fields, skills or other requirements.

### The elements must be separated by commas. Ex:Software,Python,Rust,C++ 

### Do not include spaces before or after commas or else the later cells will not be able to search for the keyword. 
### When you have listed all desired keywords, hit enter. The Keywords you entered will then be displayed. If you made
### a mistake while entering keywords, simply run the cell again and reenter your list of keywords. 

## Cell 3

### Before running this cell, you need to prepare your resumes as well as the Colab Notebook for entry. Here are the following steps:

#### 1). Go into your file explorer and make sure all the resumes you wish to evaluate are in the same folder.
#### 2). Compress that folder into a zipped folder.
#### 3). In Google Colabs, click the upload file icon to upload the zipped folder. It will look like this: ![image](https://github.com/jcwilliams0060/Las-Aguilas-Hackathon/assets/123043172/45f83faf-793e-4049-ac19-4ef5ce09c3e7)

#### 4). Create an empty folder in the Notebook's file tab by right clicking and selecting "New folder". This will be used to store the resumes extracted from the zip file.

### With that, run Cell 3. You will then be prompted to enter the name of the zip file and the name of the empty folder you created. 
### Make sure to enter both file names correctly or you will encounter an error (for the zip file, make sure to include.zip at the end).
### If the Cell runs successfully, the resumes will now be stored in the new folder.

## Cell 4

### Run Cell 4. You will be prompted to copy the file path of the new folder containing your the resumes. The folder will be located within the folder you created in the last cell (it should have same name as the zip file you uploaded). Right-click the folder name and select the "Copy path" option from the drop-down menu. Paste the file path into the command prompt and hit enter. 
### With that the resumes have been evaluated! You will see a displayed list of each resume as well as a tallied number of keywords that were found within the resume. 
### From here, we suggest selecting the resumes with the most reported keywords for further evaluation. These will most likely be the best applicants for the position in your company.
# Thank you for using Resume Radar. We wish you luck in finding your next prospective hire.