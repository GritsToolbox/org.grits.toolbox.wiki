To develop GRITS Toolbox or build a new version it is necessary to checkout 40+ repositories from GitHub. The following page shows how this can be done with little effort. There are also 10 additional projects for Java libraries in case it is necessary to update their functionality as all.  

## Prerequisite
* [Install Java JDK](Java_and_Eclipse_setup)
* [Install and configure Eclipse IDE](Java_and_Eclipse_setup)
* Download and install Git
* Create an empty Eclipse workspace

## Checkout source code 
A list of all repositories that need to be cloned from GitHub can be found in the [repository list](https://github.com/GritsToolbox/org.grits.toolbox/blob/main/doc/repository/github.grits.list). However, cloning them one by one can be time consuming. The following instruction can make this much easier:
* Create a new folder for repositories
* Copy the [repository list](https://github.com/GritsToolbox/org.grits.toolbox/blob/main/doc/repository/github.grits.list) into this folder
* Linux/Mac: Open a console/terminal and change into the created folder. Run `cat github.grits.list | xargs -L1 git clone`
* Windows: Open the file in a text editor and replace all "https:" with "git clone https:". Rename the file to _github.grits.bat_ and run it.
* This will clone all repositories in the created folder

## Import into Eclipse
It is possible to import all repositories into Eclipse in one go:
* Open Eclipse with the workspace create for GRITS Toolbox
* Select _File_->_Import..._

![Eclipse-import](https://user-images.githubusercontent.com/2267640/179848643-f418765f-eef3-4634-840e-db9e13c4560f.jpg)

* In the following dialog select "Existing Projects into Workspace"

![Eclipse-existingProject](https://user-images.githubusercontent.com/2267640/179848937-3261e01d-0101-43a2-8b78-6f2c4aa1314d.jpg)

* Click _Next >_
* In "Select root directory" choose the folder with the GRITS Toolbox repositories
* All Repositories will be shown in the "Projects" list. Make sure all are selected and click _Finish_

![Eclipse-existingProject2](https://user-images.githubusercontent.com/2267640/179849339-601fcdc0-ed39-4f8a-a5be-95e86d887c44.jpg)

* All GRITS Toolbox plugins will be added to your workspace.