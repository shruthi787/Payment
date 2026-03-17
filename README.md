# Interface-Based Payment System

## Overview
This project is a simple Java application that simulates a payment processing system. It demonstrates how different payment methods (like UPI and Credit/Debit Cards) can be processed through a unified system using **Interfaces** and **Polymorphism**. 

## Core Concepts Demonstrated
* **Interfaces:** The `Payment` interface defines a standard blueprint with the `payAmount()` method.
* **Polymorphism:** The main system handles both `UPIPayment` and `CardPayment` objects identically through the `Payment` interface reference.
* **Data Structures:** Uses a Java `ArrayList` to dynamically store and retrieve successfully generated Transaction IDs.
* **UUID Generation:** Utilizes `java.util.UUID` to generate random, unique mock transaction IDs.

## Learning Outcome
By implementing this system, students gain a practical understanding of how interfaces establish contracts in Java, and how polymorphism allows for flexible, scalable, and maintainable code.

## How to Run the Code

### Prerequisites
* Java Development Kit (JDK) installed on your system.
* A code editor like Visual Studio Code or an IDE like Eclipse/IntelliJ.

### Execution Steps (Terminal/Command Prompt)
1. Navigate to the folder containing the `PaymentSystem.java` file.
2. Compile the Java file using the following command:
   ```bash
   javac PaymentSystem.java
