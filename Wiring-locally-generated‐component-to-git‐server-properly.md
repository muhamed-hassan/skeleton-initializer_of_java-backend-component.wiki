![ice-mountain-wallpaper-3840x2160_54](https://github.com/user-attachments/assets/3372bb05-4084-4939-87e7-b90fa68092d7)

***

After using this tool from the CMD, you will get a locally generated-component (Project as an IDE-term).

You have to wire this component with git-server, so developers can start adding code to it incrementally when they start working on the required features as business needs say so.

1. create new git repository on git-server
2. use the below commands from the project's root directory on your local machine after generating the project's skeleton
```
git init
git add .   
git commit -m "add project's skeleton"   
git remote add origin git@github.com:<YOUR_GIT_USERNAME>/<REPOSITORY_NAME>.git   
git push -u origin master
```