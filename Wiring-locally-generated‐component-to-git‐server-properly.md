![ice-mountain-wallpaper-3840x2160_54](https://github.com/user-attachments/assets/3372bb05-4084-4939-87e7-b90fa68092d7)

***

After using this tool from the CMD, you will get a locally project-layout-starter for a certain kind of a Java-backend-component.

You have to wire this component with git-server, so developers can start adding code to it periodically when they start working on the required features as business requirements do.

# Git instructions inside git-repository-starter.txt:

* create new git repository on git-server

* use the below commands from the project's root directory on your local machine after generating the project's layout starter
  - ```
    git init
    git add .   
    git commit -m "add project's layout starter"   
    git remote add origin git@github.com:<YOUR_GIT_USERNAME>/<REPOSITORY_NAME>.git   
    git push -u origin master
    ```