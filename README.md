# Binary Serial Multiplier (Shift and Add Algorithm)

This project is a digital electronics simulation developed in **NI Multisim**. It implements a binary multiplier based on the sequential "Shift and Add" logic, a fundamental concept in computer arithmetic.

## How it Works
The circuit processes two binary numbers through a sequence of shifts and conditional additions:
* **Check:** If the multiplier's current bit is 1, the multiplicand is added to the partial sum.
* **Shift:** The partial sum and multiplier are shifted to prepare for the next bit.
* **Result:** The final product is displayed on the LED indicators after all cycles are complete.

## Project Components
* **74LS74 Shift Registers:** Used to store and move bits during the multiplication process.
* **Control Logic:** Manages the timing and decision-making for the "Add" step.
* **Input/Output:** Features LOAD and CLEAR controls for operands and hex displays for the result.

**Note:** The source file provided (`.ms14`) requires NI Multisim to run. The logic is based on standard digital components and can be used as a reference for hardware implementation.
