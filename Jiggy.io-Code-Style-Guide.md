# Jiggy.io Code Styling Guide
This guide is to be used as a reference to creating consistent code in the Jiggy.io project.

## Declaring variables
All variables, including local variables must declare their type.

    var myLocalNumber: number = 5;
    var myLocalString: string = giveMeSomeStringPlease();

## Getters/Setters
All Getters & Setters should be full methods in this format, where z is the variable name:

    setZ(z: number): void
    getZ(): number

We shall never use ES6 get/sets (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get).