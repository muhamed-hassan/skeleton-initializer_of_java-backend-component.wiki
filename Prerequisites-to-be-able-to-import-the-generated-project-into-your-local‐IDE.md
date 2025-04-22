![knight_by_sandara_d57587j-414w-2x](https://github.com/user-attachments/assets/82569a29-70b4-4c48-af1b-46f7885b5ca0)

Java is installed and system is aware of it by adding the `bin` directory into system-path.

Maven is installed and system is aware of it by adding the `bin` directory into system-path.

***

# Instructions: 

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

* Finally you can open it via Eclipse

***
***

# References:

* [Architectural components](https://github.com/muhamed-hassan/safe_planet/wiki/Architectural-Components)

* [One system security poc](https://github.com/muhamed-hassan/one_system_security_poc)