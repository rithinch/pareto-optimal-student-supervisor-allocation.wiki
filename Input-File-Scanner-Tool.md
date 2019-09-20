Added a new interface to scan custom excel files and spot any inconsistencies in keywords provided with the original tree taxonomy.

**Usage**:

1. You need to get the latest code from this Github Repo - either by clicking download .zip or using git clone.

1. Open **Command Prompt** from Windows Start Menu and navigate to the root location of the folder (repository) where you'll see setup.py. You can use `cd your/path/to/downloaded/folder`

1. Type in the following command to install the dependencies `pip3 install -r ./pystsup/requirements.txt`

1. Then, type in the following command to the install the package `pip3 install .`

1. To run the application type in the following command `python InputFileScanner.py`

You would need to pass the tree taxonomy file along with your student and supervisor files.

![image](https://user-images.githubusercontent.com/16920458/65338007-32dc9a00-dbc1-11e9-8b10-e6e2408edd9d.png)

Once files are selected, click the scan button.

If there are any errors found with data in file, the following error will be displayed:

![image](https://user-images.githubusercontent.com/16920458/65338054-51db2c00-dbc1-11e9-8fb3-841ce817f621.png)

The tool then automatically highlights the places in both the excel files, where there is a data inconsistency (typo, errors, etc.). Like below:

![image](https://user-images.githubusercontent.com/16920458/65338238-a8486a80-dbc1-11e9-93d8-0a2a6c7b9fff.png)

You can fix these or the keyword taxonomy file. Once you've fixed them you can run the scan again to make sure it's all good. (Running the scan after fixes with automatically removes 'red' colour highlighting 😄 ).

The tool is also made to be case insensitive now. You don't have to worry about upper or lower case differences; it should just work with them.

The process after data cleanse should be straightforward i.e. run `python GUI_Application.py` and pass the new clean files and obtain student-supervisor allocations. 🎉 