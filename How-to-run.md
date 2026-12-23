![502561568-3c29c461-2317-4e3a-82f1-1bb439776435](https://github.com/user-attachments/assets/20dc10e0-c0e1-41e6-8c42-93f3ae964af7)

***

# Instructions:

* Clone the project of this **command-line application**.

* Execute this command from the project's root directory.
  - ```
    g++ main.cpp -o C:\skeleton-initializer_of_java-backend-component\pls
    ```    
  - This adds the latest version of the executable `pls` under this path `C:\skeleton-initializer_of_java-backend-component`.

* **Environment preparation:** 
  - [Java](https://drive.google.com/file/d/1_EZR-qYT2aVMNulYElEqoCzYd6YhgoaK/view?usp=sharing) is installed and system is aware of it by adding the `bin` directory into system-path.
  - [Maven](https://github.com/muhamed-hassan/safe_planet/wiki/Prepare-maven-building-tool-in-development-environment) is installed and system is aware of it by adding the `bin` directory into system-path.
  - Add this to your system path to be able to execute the generated executable from the anywhere using the CMD:
    - `C:\skeleton-initializer_of_java-backend-component`
  - Create this folder to have the generated project layout starters later.
    - It matches the output directory in the latter command.
      - ```
        cd D:\
        mkdir skeleton-initializer
        ```

* Generate project's layout starter using the below:
  - ```
    pls -project-name=<PROJECT-NAME> -component-purpose=<COMPONENT-PURPOSE> -output-directory=<PATH-OF-OUTPUT-DIRECTORY>
    ```
  - Usage:
    - First argument `<PROJECT-NAME>`: 10 to 50 letters in a small case separated by dash `-` or underscore `_`
    - Second argument `<COMPONENT-PURPOSE>`: can have one of the below values
      - web-interface
      - web-interface-with-messaging
      - scheduled-jobs
      - scheduled-jobs-with-messaging
      - authentication
      - users-administration
    - Third argument `<PATH-OF-OUTPUT-DIRECTORY>`: valid path in your system
  - Sample:
    - ![image](https://github.com/user-attachments/assets/b911386c-9080-4cdd-adc4-45e4c9f31f2c)

* Then execute `mvn clean install` inside project's root directory and make sure you have an internet connection.

* Finally you can open it via Eclipse IDE.