**HARDWARE DETAILS.**

*What we have on a board? On the schematic diagram* (**Pic 1**) *it's included into a purple rectangle. It's no exactly same what we have, but main features are present here. Pins 9(En), 10(R/W), 11(Rs) and 12 (PCF8574 chip) are connected to keypad's inputs (look at [plain keypad explanation](https://github.com/ska-la/kPad_i2c/wiki/Plain-keypad-How-To)). Pins 4-7 (D4-D7) are connected to a keypad's outputs and pulled up (to +5V) with 1 kOhm resistors (4 pieces) each.*

**Pic 1**

![Pic 1](https://github.com/ska-la/kPad_i2c/wiki/images/img-50.jpg)

*Pins 4-7 of PCF8574 correspond to a LCD I2C interface board's pins into a green rectangle* (**Pic 2**). *And pins 9-12 correspond to pins into a domain with red border. Red and green rectangles on Pic 2 are corresponding to the same colors rectangles on Pic 1.*

**Pic 2**

![Pic 2](https://github.com/ska-la/kPad_i2c/wiki/images/img-51.jpg)

<table width="75%"><tr>
<td width="50%" align="center"><h5>Pic 3</h5></td>
<td align="center"><h5>Pic 4</h5></td>
</tr><tr>
<td width="50%" align="center"><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-52.jpg" width="85%"/></td>
<td align="center"><img src="https://github.com/ska-la/kPad_i2c/wiki/images/img-53.jpg" width="85%"/></td>
</tr></table>

**CAUTION!**

* *Don't remove a cap into a purple oval* (**Pic 2**). *It's responsible for the signal on board's pin 16 is correct.*
* *Don't forget to change i2c address the board if you have device (like LCD) with the same I2C/TWI adapter. Simply solder one of the address pairs (A0-A2 into a domain of I2C address selector* **Pic 2**).

---

**SOFTWARE.**

*Test an included example kPad_i2c.ino .*
