#kPad_i2c Wiki

**HARDWARE REQUIREMENTS.**

* *Any keypad with 8(or less)-pins connector* **Pic 1-3.** *I will assume to work with a keypad has 8-pins connector* **Pic 4.**
* *I2C/TWI adapter for LCD (like 16x2 or 20x4) with PCF8574 interface chip (or any 8-bit I/O expander may be accepted, look at his reference)* **Pic 5.**
* *Jumper wires and four 1kOhm resistors.*

*Last two items are needed to realize keypad behind an i2c converter.*

**SOFTWARE FEATURES.**

Methods:
* *init() acepts a parameter only when you realize i2c interface (i2c adapter address).*
* *setDelay() - non-blocking method (simply ignores your input during a delay time), sets up a delay magnitude. There is a default delay (250 msec). If you don't like the delay, set another. There isn't an input verifying, so use only sanity values of msecs (from 100 to 500 for example).*
* *read() returns a token of a pressed key.*

<h5><span id="install">INSTALL.</span></h5>
*To use the library in a sketch, select it from Arduino IDE's menu* **Sketch > Import Library > Add Library**.

---

* [**HOWTO FOR PLAIN KEYPAD.**](https://github.com/ska-la/kPad_i2c/wiki/Plain-keypad-How-To)
* [**HOWTO FOR I2C KEYPAD.**](https://github.com/ska-la/kPad_i2c/wiki/I2C-keypad-How-To)

---

'<table width="85%" rules="none" border="0"><tr>
<td width="33%" align="center"><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-1.jpg" width="85%" height="85%"/></td>
<td width="33%" align="center"><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-3.jpg" width="85%" height="85%"/></td>
<td width="33%" align="center"><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-4.jpg" width="85%" height="85%"/></td>
</tr><tr><td width="33%" align="center"><h5>Pic 1</h5></td><td width="33%" align="center"><h5>Pic 2</h5></td><td width="33%" align="center"><h5>Pic 3</h5></td>
</tr></table>
<br>
<table width="50%" rules="none" border="0"><tr>
<td width="50%" align="center"><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-0.jpg" width="50%" height="50%"/></td>
<td width="50%" align="center"><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-2.jpg" width="50%" height="50%"/></td>
</tr><tr><td width="50%" align="center"><h5>Pic 4</h5></td><td width="50%" align="center"><h5>Pic 5</h5></td>
</tr></table>'

---
