![gregor_the_fortress_by_barretfrymire_dglpas3-fullview](https://github.com/user-attachments/assets/2eb5ad63-86da-4d19-883e-e22e66a985e7)

# Instructions:

* Download the executable form of this **`command-line utility`**.  

* **Environment preparation:** 
  - [Java](https://drive.google.com/file/d/1_EZR-qYT2aVMNulYElEqoCzYd6YhgoaK/view?usp=sharing) is installed and system is aware of it by adding the `bin` directory into system-path.
  - [Maven](https://github.com/muhamed-hassan/safe_planet/wiki/Prepare-maven-building-tool-in-development-environment) is installed and system is aware of it by adding the `bin` directory into system-path.

* Navigate to the folder where you have downloaded this **`command-line utility`** using the CMD, so you can use the below command easily.
  - You shall find the output of this tool beside the executable, then you have to move it to another folder, so you can start working on it.
  - ![image 1](https://github.com/user-attachments/assets/79116451-9ca4-4c2c-be08-fd53838b8789)
  - ![image 2](https://github.com/user-attachments/assets/ffb277e7-083c-4577-9b1e-e33c5d84a207)

* Generate project's skeleton using this command: `skeleton-initializer_of_java-backend-component -component-purpose=<component-purpose> -output-directory=%cd% -project-name=<project-name>` where those 3 arguments are mandatory as below:
  - First argument `<component-purpose>`
    - web-interface
    - web-interface-with-messaging
    - scheduled-jobs
    - scheduled-jobs-with-messaging
    - authentication-component
    - users-administration-component
  - Second argument `output-directory` where `%cd%` prints the current working directory which means generating the project's skeleton beside the executable
  - Third argument `<project-name>`

* Then execute `mvn clean package` inside project's directory and make sure you have internet connection

* Finally you can open it via Eclipse IDE