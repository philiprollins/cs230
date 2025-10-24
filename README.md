# CS 320 Software Testing, Automation, and Quality Assurance Portfolio

## Project Overview

This repository contains artifacts from my work in CS 320, demonstrating my skills in software testing, automation, and quality assurance. The project showcases my ability to develop robust Java applications with comprehensive unit testing, input validation, and secure coding practices.

### Contact Service Application (Project One)
- **Contact.java**: The Contact class with immutable contact IDs and validated fields
- **ContactService.java**: Service class for managing contacts with CRUD operations
- **ContactTest.java**: Comprehensive unit tests for the Contact class with 24 test cases
- **ContactServiceTest.java**: Unit tests for the ContactService class with 12 test cases

These files demonstrate:
- Input validation and defensive programming
- Unit testing using JUnit 5
- Test coverage for both valid and invalid inputs
- Error handling with appropriate exceptions
- Service layer design patterns

## Reflections

### How can I ensure that my code, program, or software is functional and secure?

Ensuring functionality and security requires a multi-layered approach. Throughout this course, I've learned to implement comprehensive unit testing that validates both expected behavior and edge cases. In the Contact Service project, I created extensive test suites that verify input validation, boundary conditions, and error handling. Security starts at the code level with defensive programming practices validating all inputs before processing, using immutable fields where appropriate (like the contactID), and throwing meaningful exceptions for invalid operations. I also learned the importance of preventing common vulnerabilities such as SQL injection and buffer overflows by implementing strict input validation rules. Regular testing, code reviews, and following secure coding standards are essential practices that I will carry forward in my development work.

### How do I interpret user needs and incorporate them into a program?

Interpreting user needs begins with carefully analyzing requirements documents and understanding the problem domain. In this course, I translated user requirements into specific technical specifications. For example, the Contact Service requirements specified field length constraints and data validation rules, which I implemented through validation logic in the constructor and setter methods. I learned to think about not just what the user wants the software to do, but also how they expect it to behave in error conditions. This means considering edge cases, such as what happens when someone tries to add a contact with a duplicate ID or update a non-existent contact. By writing tests before or alongside the code (test-driven development principles), I ensure that the implementation truly meets the stated requirements and handles exceptional scenarios gracefully.

### How do I approach designing software?

My approach to software design has evolved to be more systematic and test-oriented. I now start by understanding the requirements thoroughly and breaking them down into smaller, manageable components. For the Contact Service project, I designed separate classes for the Contact model and the ContactService management layer, following the single responsibility principle. I consider data structures early in the design process using a HashMap for the ContactService allowed for efficient contact lookups by ID. I also design with testability in mind, ensuring that methods have clear inputs and outputs that can be easily validated. Security and data integrity are built into the design from the start, not added as afterthoughts. This includes deciding which fields should be immutable, what validation rules are necessary, and how to handle errors gracefully. Finally, I've learned that good software design is iterative writing tests often reveals design improvements that make the code more maintainable and robust.

## Skills Demonstrated

- **Unit Testing**: Created comprehensive test suites using JUnit 5 with high code coverage
- **Test-Driven Development**: Designed tests to verify requirements and uncover edge cases
- **Input Validation**: Implemented robust validation to ensure data integrity and security
- **Error Handling**: Used exceptions appropriately to handle invalid operations
- **Object-Oriented Design**: Applied SOLID principles in class design
- **Java Programming**: Demonstrated proficiency in Java syntax, collections, and best practices
- **Quality Assurance**: Applied systematic testing strategies to ensure software reliability

## Technologies Used

- Java
- JUnit 5
- Object-Oriented Programming principles
- Test-Driven Development methodology

## Course Information

- **Course**: CS 320 - Software Testing, Automation, and Quality Assurance
- **Institution**: Southern New Hampshire University
- **Date**: October 2025