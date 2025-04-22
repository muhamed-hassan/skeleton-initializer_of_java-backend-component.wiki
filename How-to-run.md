![gregor_the_fortress_by_barretfrymire_dglpas3-fullview](https://github.com/user-attachments/assets/2eb5ad63-86da-4d19-883e-e22e66a985e7)

# Instructions:

* Download the executable form of this **`command-line utility`**.  

* **`PRE-CONDITION:`** 
  - Add the `bin` directory of **MinGW Compiler** to system-path
  - Move the executable form of this **`command-line utility`** into **C:\Program Files** folder, then add its folder to system-path

* Run from CMD: `skeleton-initializer_of_java-backend-component -component-purpose=<component-purpose> -output-directory=%cd% -project-name=<project-name>` where those 3 arguments are mandatory as below:
  - First argument `<component-purpose>`
    - web-interface
    - web-interface-with-messaging
    - scheduled-jobs
    - scheduled-jobs-with-messaging
    - authentication-component
    - users-administration-component
  - Second argument `output-directory` where `%cd%` prints the current working directory which means generating the project's skeleton beside the executable
  - Third argument `<project-name>`