The panel circuit consists of:

- 2x 74595 8bit Shift Registers.
- 1x Self Oscillating Buzzer.
- 1x 7 Segment, 3 digit LED display. (For temperature or error codes)
- 1x 7 Segment, 1 digit LED display. (For temperature scale)
- 3x Single colour LEDs
- 1x Dual color LED.
- 4x PNP Transistors for enabling LED banks. (Bits ~ low to enable)
- 1x NPN Transistor for buzzer. (Bit 9 high to enable)
- 7x Tactile buttons.

The two registers are chained to for a 16bit output.
There are three types of data shifted into the registers:
- Clear buffer. This includes an inverted bit to set buzzer current state (0xFEFF and 0xFFFF respectively).
- Set digit/LEDs.
- Set button row live.

So to read, we should try to emulate how the shift register works.
We have access to Clock, Latch and Data.

- Create a 16bit buffer, i.e. uint16_t.
- A clock cycle should:
  - Left-shift the buffer by one.
  - Set the LSB to the Data pin state.

- A Latch cycle should:
  - Action the data stored in the buffer:
    1) Check the bits that set the PNP transistors to know which segment is being set.
    2) As digits are finite, use a lookup to return digit.

Considerations:
- Speed. Will it eat a lot of CPU? Can we read the data from any point?
- Existing hardware. Can we use the SPI peripheral?
- Writing. Without affecting display or causing unnecessary beeps.
- Display change during button press (i.e. Temperature up/down)

What we know:
- Before any display write, a 'flush' is made.
- Display patterns are cycled through between 24 and 34 times (6 times per segment), then a single read is made.
- As the display pattern count can vary, we shouldn't rely on counting them - it suggest the controller has a timer interrupt to do the button reads, plus the sync may skew on temperature button presses.
- There are 8 read patterns (My panel has only 7 buttons).
- Each pattern is unique, but in the same order.
- However EVERY pattern sets the buzzer, but we can mask that off.

Theory:
- Speed:
  - We could clock the uC at 160MHz (in respects to the ESP8266) to squeeze extra free cycles per display clock cycle.
  - Assuming no SPI, interrupts would be used. We could enable/disable when required.

- Existing hardware:
  - SPI uses separate read/write pins, which we could tie together.
  - Unsure 'how' granular the pin control is. The logic analyser suggests 'write-back' is made on 1/4 of a Clock cycle. Feels 'hacky' to abuse the SPI, when we could make the code 'cleaner' by bit-banging.

- Writing:
  - The logic analyser capture when a button pressed, suggests that the data line gets pulled low when the buttons enable line is pulled low. This also only happens on the last clock and is immediately cleared on latch change.
  - To sync when the button writes start, we can compare the buffer on latch rising, change the pin direction and set its state, then 'reset' the pin on the latch falling edge.
  - The pin write attempt could be continued until three conditions are met:
    - Timeout. (Average press length we would abitrarily say is 500ms)
    - Buzzer enables. (Suggests the controller acknowleges a button press)
    - Lamp changes state.
