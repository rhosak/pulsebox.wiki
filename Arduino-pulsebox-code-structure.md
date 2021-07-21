# Starting from an empty `.ino` file
An empty Arduino `.ino` source code file looks like this:

```C
void setup() {
  // put your setup code here, to run once:

}

void loop() {
  // put your main code here, to run repeatedly:

}
```

The `setup()` function is used for Arduino configuration, whereas the `loop()` function is intended for code that is run on repeat indefinitely.

# Setting up the pulsebox with `setup()`

## Disabling interrupts
A pulsebox is an application where timing accuracy is critical. However, if the Arduino received an interrupt during a pulse sequence, other code would be executed immediately and the timing of the sequence would be thrown off. To prevent this, we disable interrupts. First we iterate through all numbered Arduino pins and detach any possible interrupts:

```C
for (int i=1; i<=78; i++)
   detachInterrupt(i);
```

As a next step we disable interrupts in this way:
```C
void __disable_irq(void);
```

__Note: whether or not the second step is redundant was not tested. During development and testing, no effect of an interrupt was observed.__

## Pulsebox pin configuration
As discussed in [sss](../Pulsebox-channel-to-pin-mappings)

to configure the pins of the Arduino board, set up serial communication, etc.
We will use `setup()` to set our pulsebox pins as outputs and enable writing to them. Also, we will configure the pulsebox to run in one of two modes: (1) _triggered_ mode when the pulsebox waits for _start_ signal on its _trigger pin_ to start the pulse sequence, and (2) _continuous/repeat_ mode, when the sequence is being repeated over and over again, with an optional _delay_ being inserted between repetitions.

The `loop()` is intended for code that the Arduino runs on repeat indefinitely. We will not use the `loop()` function here and keep it empty:

```C
void loop() {
   ;
}
```

A multi-channel digital pulse sequence can be broken down into two parts (or _events_):

1. **State change**: when the state (`HIGH`/`LOW`) of one or more output channels is changed
2. **Delay**: A period of time between state changes

These two events have their corresponding code blocks &mdash; pieces of Arduino Due code. By composing these code blocks into one large `.ino` source code file the Arduino Due can produce pulse sequences.

## State change
The state change is made by writing into the `REG_PIOC_ODSR` register. For example, to set channels 1 and 2 to `HIGH`, we use the following `C` statement:
```C
REG_PIOC_ODSR = 0b101;
```
For our example, channel 1 is mapped to `PORTC` bit 1 and channel 2 to bit 3.

## Delay
If our pulsebox code consisted only of state change code blocks, we would find that the actual state changes, when measured on an oscilloscope, would be separated by a two-clock interval (for the default 84 MHz master clock of Arduino Due, this is about 24 ns). If we wish to have more control over the delay between state changes, we need to add a delay code block. Here we present two approaches, each suitable for a different scenario.

### No-operation (NOP) delay
By repeatedly using the `NOP` assembly instruction between two output changes, it is possible to increment the delay by one-clock steps (12 ns for the default Arduino clock):
```C
REG_PIOC_ODSR = 0b1;  /* set channel 1 to HIGH */
asm volatile("NOP\n");  /* + 12 ns */
asm volatile("NOP\n");  /* + 12 ns */
asm volatile("NOP\n");  /* + 12 ns */
REG_PIOC_ODSR = 0b0;  /* set channel 1 to LOW */
```
With three `NOP` instructions used in the example, we added three clocks (36 ns) to the always present two-clock (24 ns) interval, making the total duration between output changes 24 ns + 36 ns = 60 ns.

### Loop delay
For longer delays, a certain number of iterations through a _delay loop_ is performed. The higher the iteration count, the longer the delay.

#### Illustration: C implementation
The delay loop can be understood as an empty `C` `for` loop:
```C
REG_PIOC_ODSR = 0b1;  /* set channel 1 to HIGH */

int iters = 10;  /* we will iterate the loop 10 times */
int i;  /* we will hold the current iteration count here */
for(i = 0; i < iters; i++) {
   ;  /* do nothing
}

REG_PIOC_ODSR = 0b0;  /* set channel 1 to LOW */
```

It should be noted that the `C` compiler will try to optimize the code and eliminate parts it considers unnecessary. As nothing effectively happens in the loop above, there is a significant chance that it will be eliminated and the desired delay will not be produced. This was the result of our testing, even after changing the optimization flags of the `gcc` compiler.

#### Assembly implementation
Our approach relies on the inline assembly implementation of the example above:
```C
REG_PIOC_ODSR = 0b1;  /* set channel 1 to HIGH */

asm volatile (
   "MOVW R1, #0x14\n"  // 20 iterations, approx 1.2 microsec delay
   "MOVT R1, #0x0\n"
   "LOOP0:\n\t"
   "NOP\n\t"
   "SUB R1, #1\n\t"
   "CMP R1, #0\n\t"
   "BNE LOOP0\n"
);

REG_PIOC_ODSR = 0b0;  /* set channel 1 to LOW */
```
This loop, step by step, does the following:

1. Setting the 32-bit iteration variable into a general-purpose register `R1`. This is done in two steps. The lower 16 bits are stored using `MOVW R1, #0x14` and the upper 16 bits with `MOVT R1, #0x0`. In our example, we wish to set the iteration count to 20, which is `0x14` in hexadecimal. The lower 16 bits are `0x0014` and the upper 16 bits are `0x0000`.

2. The delay loop

   2.1. Starting the loop. `LOOP0:` is the _loop label_. After the end of each loop iteration, program execution returns back here, until the number of performed iteration matches the desired iteration count.

   2.2. Do nothing. `NOP` is a no-operation instruction.

   2.3. Decrement the iteration count by one: `SUB R1, #1`

   2.4. Check if iteration counter reached zero: `CMP R1, #0`

   2.5. If the iteration counter is non-zero, go back to the start of the loop: `BNE LOOP0`

3. End of the loop: If the value of the iteration counter was zero in step 2.5., the loop finishes.

##### Some important points about the `ASM` loops
* **When using multiple `ASM` loops in one `.ino` source code** you must ensure that each delay loop has a unique label. We choose to use the `LOOP#` format for the loop labels, with the `#` being a unique number starting from zero and incrementing as loops are added.
* **Limiting the iteration count variable to 16 bits** can get around the process of writing into the `R1` register in two steps. In such case it is possible to use only the `MOVW` or `MOV` instruction.
* **Alternative `ASM` loops** have been experimented with during development. Choosing a different `ASM` loop can have two notable effects: (1) different minimal delay (e. g. delay obtained with a one-iteration loop), and (2) different delay _granularity_ (e. g. the delay time increment accopmanied by increasing the iteration count by one). The `ASM` loop presented above was chosen because its linearity &mdash; changing the iteration count from 1 to 2 prolonged the delay by the same amount as when going from 100.000 to 100.001 iterations. This was not necessarily observed for the other variants, where linearity was broken, especially for very low iteration counts. Still, the alternative `ASM` delay loops are presented below:

```C
/* no-NOP loop */
asm volatile(
   "MOVW R1, #0x14\n"
   "MOVT R1, #0\n"
   "LOOP0:\n\t"
   "SUB R1, #1\n\t"
   "CMP R1, #0\n\t"
   "BNE LOOP0\n"
);

/* SUBS, no-NOP loop */
asm volatile(
   "MOVW R1, #0x14\n"
   "MOVT R1, #0\n"
   "LOOP0:\n\t"
   "SUBS R1, #1\n\t"
   "BNE LOOP0\n"
);

/* SUBS, no-NOP, 16-bit only loop */
asm volatile(
   "MOV R1, #0x14\n"
   "LOOP0:\n\t"
   "SUBS R1, #1\n\t"
   "BNE LOOP0\n"
);
```

##### Resources for the assembly language for Arduino Due's Atmel SAM3X8E MCU.

The manual for the used MCU---with details on the `ASM` instruction set---is a useful reference when playing around with the `ASM` delay loops. Arduino Due is based on the Atmel SAM3X8E MCU. [Here is the link to the datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-11057-32-bit-Cortex-M3-Microcontroller-SAM3X-SAM3A_Datasheet.pdf). The instruction set summary starts on [page 81](http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-11057-32-bit-Cortex-M3-Microcontroller-SAM3X-SAM3A_Datasheet.pdf#G2.1069810).
