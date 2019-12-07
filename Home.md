# The Preliminaries 

## Practicum Top 3 Ideas
Group 17: Brigham Webster, Sarah Mehler, Jens Evans, Jose Alvarez

Piggy Bank - group decided on the child's piggy bank for the practicum project
There will be different coin slots for quarters, dimes, nickels and pennies. Every time a coin is inserted into the appropriate slot a sensor (sensor) will recognize this and count what has been inserted. An LCD display screen will display the current amount inside the bank which can be cleared/reset with a button. The atmega328 (controller) will control the LCD (actuator). 

Morse Code Decoder
We will have a device that accepts input from a button in the form of morse code (sensor). The atmega328 (controller) will decode the morse and display it on an LCD screen (actuator). 

Back up beeper
For cars that are outdated/not equipped with the back up rear view cameras or warning signals we will use a sensor that you can attach to the back of a car. It will produce a loud sound and light (actuator) when the sensor gets within a certain range of an object. Additionally the light and sound frequency and intensity will increase as the sensor continues to move closer to an object. This is controlled by atmega328 (controller).

Conclusion: We chose the piggy bank because it sounded interesting to implement and had various challenges that all of has had not dealt with before. The piggy bank practicum idea can be divided into several components that we can developed modularly. Additionally, the piggy bank is of realistic complexity for the timeline that we have.

## Product Design Specifications (PDS)
### Executive Summary / Concept of Operations

The Child’s Bank is a device that counts coins and displays the amount of money accrued. The bank is intended as a learning and motivation device for children, to help them keep track of how much money they have saved. To use the piggy bank, you put coins into the slot(s), and the bank automatically keeps a record of what has been entered. 

### Brief Market Analysis

The intended audience are parents who are interested in teaching their children about money. The competition would be conventional piggy banks. Our product is different because it not only helps children save money but also teaches them and is interactive. This will sell for about 20 dollars because the processing requirements are low which will require a simple chip. The device will also have a simple mechanical design for the coin storage that will be easily mass produced and batteries are sold separately.

### Requirements

MUST
* Count coins (pennies, nickels, dimes, and quarters)
* Store Coins
* Be easy to use
* Display the amount of money that has been added in a clear and obvious way
* Use atmega328 processor
* Be PCB-based with 25% surface mount components
SHOULD
* Run on a battery
* Have an attractive enclosure
* Make the Mario coin sound when you insert a coin

MAY
* Sort coins
* Be able to set a goal
* Have a 3D printed animal-shaped enclosure

## Schedule
![](https://user-images.githubusercontent.com/56410998/68412613-66f42600-0141-11ea-8021-2d9aa4191e56.png)

# Design

## System Architecture

High Level Block Diagram
![](https://lh5.googleusercontent.com/zldqLeDTyBGSobYxeMNGfzWZkUG0JEQBCAUCIiLL4NZ7bhBwTpCyJSA3qLzLyMpw6ireW6jPadqBuV36hpbQkMP1tClCFISg9AWesbWL864YGfmu9WFrVugUTo6D2xca6En-kc19)

## Design Specification

* The sensor will be a switch with enough sensitivity to be set by the weight of a coin.
* The processor will be an ATMEGA328
* The things that will be actuated are the inputs to the LCD screen
* The power supply will be about 5 Volts (Battery or USB)
* The mechanical design may be a wooden box with coin slots cut in and a lid to open it if we do not hit our must or may goals for a better box.
* We are going to use the Arduino development environment

## Next Level Design
![](https://user-images.githubusercontent.com/56410922/68879600-8a2d5100-06be-11ea-8b35-b41e1d7f29c3.JPG)

## Schematic Rev1
![](https://user-images.githubusercontent.com/56410922/67641098-95aa0b00-f8bc-11e9-92e3-aeb52b09ab04.JPG)

## PCB Layout Rough Draft
![](https://user-images.githubusercontent.com/56410922/68831709-f9298c00-0663-11ea-89eb-1fa4792a1a39.png)

## Arduino Prototype
![](https://user-images.githubusercontent.com/56410922/67911239-2134cd80-fb43-11e9-9fe4-fae47228bbf8.jpg)

Several of the parts that we need haven't arrived yet. The first prototype was done with an arduino just to verify that the code is working. Instead of sensors buttons were used to simulate the quarter/dime/nickel/penny. As soon as the voltage regulator and sensors arrive will need to update prototype and implement on atmega328PU without the arduino PCB.

## Breadboard Prototype
![](https://user-images.githubusercontent.com/56410922/70367164-57f0b880-1852-11ea-8dd8-b8cdb251d92d.jpg)
The breadboard circuit used to test the atmega328p LCD and sensor integration. 

![](https://user-images.githubusercontent.com/56410922/70367144-2677ed00-1852-11ea-8749-42176aefd350.jpg)
The sensor wiring prototype used in the breadboard and PCB circuit integrations.

## Final Schematic
![](https://user-images.githubusercontent.com/56410922/70367508-68eef900-1855-11ea-9331-2762c91544a3.JPG)

## Final Board Layout
![](https://user-images.githubusercontent.com/56410922/70367512-6d1b1680-1855-11ea-94a2-b3ec7599ab2b.JPG)

## BOM
![](https://user-images.githubusercontent.com/56410922/68831859-53c2e800-0664-11ea-8105-b0e81e0ab599.JPG)

## Electrical and Mechanical Integration
![](https://user-images.githubusercontent.com/56410922/70367684-26c6b700-1857-11ea-9d06-6a0176f5cee0.png)

## First Fully Functional Prototype
![](https://user-images.githubusercontent.com/56410922/70367521-8328d700-1855-11ea-89b8-01b96d2bad83.JPG)

