#kPad_i2c Wiki

**HARDWARE REQUIREMENTS.**

* *Any keypad with 8(or less)-pins connector* **Pic 1-3.** *I will assume to work with a keypad has 8-pins connector* **Pic 4.**
* *I2C/TWI adapter for LCD (like 16x2 or 20x4) with PCF8574 interface chip (or any 8-bit I/O expander may be accepted, look at his reference)* **Pic 5.**
* *Jumper wires and four 1kOhm resistors.*

*Last two items are needed to realize keypad behind an i2c converter.*

**SOFTWARE FEATURES.**

Methods:
* *init() acepts a parameter only when you realize i2c interface (i2c adapter address).*
* *setDelay() - non blocking method (simply ignores your input during a delay time), sets up a delay magnitude. There is a default delay (250 msec). If you don't like the delay, set another. There isn't an input verifying, so use only sanity values of msecs (from 100 to 500 for example).*
* *read() returns a token of a pressed key.*

---

* [**HOWTO FOR PLAIN KEYPAD.**](https://github.com/ska-la/kPad_i2c/wiki/Plain-keypad-How-To)
* [**HOWTO FOR I2C KEYPAD.**](https://github.com/ska-la/kPad_i2c/wiki/I2C-keypad-How-To)

---

**Pic 1**

![Pic1](https://github.com/ska-la/kPad_i2c/wiki/images/img-1.jpg)

**Pic 2**

![Pic2](https://github.com/ska-la/kPad_i2c/wiki/images/img-3.jpg)

**Pic 3**

![Pic3](https://github.com/ska-la/kPad_i2c/wiki/images/img-4.jpg)

---

'<table><style scoped>
table {width: 100%;rules: none;border: 0;}
td {align: center;}
h5 {color: red;}
</style>
<tr><td><h5>Pic 4</h5></td><td><h5>Pic 5</h5></td></tr><tr>
<td><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-0.jpg"/></td>
<td><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-2.jpg"/></td>
</tr></table>'

---
