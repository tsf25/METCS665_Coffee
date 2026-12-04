| CS-665       | Software Design & Patterns |
|--------------|----------------------------|
| Name         | Tiansheng_Fu               |
| Date         | 10/04/2026                 |
| Course       | Fall 2026                  |
| Assignment # | [1]  |

# Assignment Overview

This project implements a fully automated hot beverage vending machine for coffee and tea. The machine can prepare three coffee beverages (Espresso, Americano, and Latte Macchiato) and three tea beverages (Black Tea, Green Tea, and Yellow Tea).

Users can select a beverage and add milk and sugar as condiments. Each condiment can be added in quantities from 0 to 3 units, and the system prevents more than 3 units of either condiment from being added to a drink. The project also implements the optional pricing requirement by calculating the final beverage price using a base price and additional charges for milk and sugar.

The project does not require a graphical user interface. User interactions and expected behavior are verified using JUnit tests, and a simple Main class is included to demonstrate the vending machine functionality.


# GitHub Repository Link

https://github.com/tsf25/cs-665-assignment-1.git

# Implementation Description

## Flexibility

The implementation is designed to make it easier to add or remove beverage types in the future. The Beverage class contains the common information and behavior shared by all drinks, while the BeverageStrategy interface separates beverage preparation from the main beverage object. The current implementation uses CoffeeStrategy for coffee beverages and TeaStrategy for tea beverages.

Adding another specific beverage does not require creating a new class with duplicated condiment or pricing logic. A new Beverage can be created with the appropriate name, preparation strategy, and base price. If a new type of preparation behavior is needed, a new class can implement BeverageStrategy without changing the existing Beverage or VendingMachine classes.

## Simplicity and Understandability

The implementation keeps responsibilities separated and uses a small number of classes. Beverage manages beverage information, condiment amounts, preparation delegation, and pricing. VendingMachine manages beverage selection and delegates requests to the selected beverage. The strategy classes contain the preparation behavior for coffee and tea.

This structure keeps the code easy to read and maintain because each class has a clear purpose. The implementation also uses straightforward validation for condiment limits and invalid values.

## Avoiding Duplicated Code

Common functionality is kept in the Beverage class instead of being repeated in separate classes for Espresso, Americano, Latte Macchiato, Black Tea, Green Tea, and Yellow Tea. The same condiment rules and pricing calculation are therefore reused for every beverage.

The Strategy Pattern also avoids duplicating beverage preparation logic inside the vending machine. Instead of using separate conditionals for coffee and tea, the machine works with the common BeverageStrategy interface.

Avoiding duplicated code makes the program easier to maintain and reduces the chance that the same rule would need to be changed in multiple places.

## Design Pattern

The implementation uses the Strategy Pattern. BeverageStrategy defines the preparation behavior, while CoffeeStrategy and TeaStrategy provide the concrete preparation implementations.

The Beverage class uses composition by storing a BeverageStrategy object. This allows the preparation behavior to vary without changing the Beverage class itself. The Strategy Pattern was chosen because the assignment includes different beverage preparation behaviors and the design can be extended without placing all preparation logic into the VendingMachine class.

## Design Revision: Inheritance to Composition

During the development of the project, I initially considered using inheritance to represent the different beverage types. After reviewing the class notes and considering the design more carefully, I changed the implementation from an inheritance-based approach to composition.

The revised design uses a BeverageStrategy object inside the Beverage class. CoffeeStrategy and TeaStrategy provide the different preparation behaviors. This allows a beverage to use a preparation strategy without requiring separate inheritance relationships for each type of drink.

This change improves the project by reducing duplicated code and separating common beverage information from beverage preparation behavior. The Beverage class can manage information such as the beverage name, condiment amounts, and price, while the strategy classes handle how the beverage is prepared. It also makes the design easier to extend because a new preparation behavior can be added by implementing BeverageStrategy without changing the existing Beverage or VendingMachine classes.

The change also makes the responsibilities of the classes clearer and keeps the overall implementation simpler and easier to maintain.

# UML Class Diagram

The UML class diagram contains the five essential components of the application:

- Beverage
- VendingMachine
- BeverageStrategy
- CoffeeStrategy
- TeaStrategy

CS665_UML_Class_Diagram.pdf

## Maven Commands

Apache Maven is used to compile the project, run the automated tests, and perform code-quality checks.

Compile
Compile the project:
mvn compile

Perform a clean compilation:
mvn clean compile

JUnit Tests
Run all JUnit tests:
mvn test

Perform a clean test run:
mvn clean test

The project contains five JUnit tests covering condiment amounts, condiment limits, pricing, beverage preparation, and invalid machine states.
SpotBugs
Run SpotBugs static analysis:
mvn spotbugs:gui

Checkstyle
Generate the Checkstyle report:
mvn checkstyle:checkstyle

The report is generated at:
target/site/checkstyle.html

## References

The following sources were consulted during the design, implementation, testing, and code-quality review of this project.
Software Design and Java
- Strategy Pattern and delegation:
  https://course.khoury.northeastern.edu/cs3500/lec_strategies_decorators_notes.html
- Strategy Pattern, delegation, and design patterns:
  https://www.cs.cmu.edu/~charlie/courses/17-214/2021-spring/slides/20210218-delegation-inheritance-design-patterns.pdf
- Java classes and objects:
  https://docs.oracle.com/javase/tutorial/java/javaOO/
- Java IllegalArgumentException:
  https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/IllegalArgumentException.html
- Java main method and console output:
  https://cs.dartmouth.edu/cs10/notes1.html
JUnit Testing
- JUnit testing concepts:
  https://www.cs.cornell.edu/courses/JavaAndDS/eclipse/Ecl06JUnitTesting.html
- JUnit assertEquals:
  https://www.cs.cornell.edu/courses/JavaAndDS/eclipse/Ecl06B_JUnitAssertEquals.html
- JUnit exception testing:
  https://courses.cs.cornell.edu/cs2110/2025sp/assignments/a4_handout.html
- JUnit 4:
  https://junit.org/junit4/
Build and Code Quality Tools
- Apache Maven:
  https://maven.apache.org/
- Google Java Style Guide:
  https://google.github.io/styleguide/javaguide.html
- SpotBugs Maven documentation:
  https://spotbugs.readthedocs.io/en/latest/maven.html
- SpotBugs:
  https://spotbugs.github.io/
- Checkstyle:
  https://checkstyle.org/