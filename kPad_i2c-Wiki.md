**HARDWARE REQUIREMENTS.**

* *Any keypad with 8(or less)-pins connector. I'll assume to work with keypad has 8-pins connector.*
* *I2C/TWI adapter for LCD (like 16x2 or 20x4) with PCF8574 interface chip (or any 8-bit I/O expander may be accepted, look at his reference).*
* *Jumper wires and four 1kOhm resistors.*

*Last two items are needed to realize keypad behind an i2c converter.*

**HOWTO FOR PLAIN KEYPAD.**

*Simply connect your keypad to digital pins of Arduino board. Download and copy the library to* sketchbook/libraries/ *and then use example kPad_simple.ino or include the library to your sketch:*

```
#include "kPad_i2c.h"
...
void setup() {
```

**Pic 1**

![Pic1](https://github.com/ska-la/kPad_i2c/wiki/images/img-0.jpg)

**Pic 2**

![Pic2](https://github.com/ska-la/kPad_i2c/wiki/images/img-1.jpg)

**Pic 3**

![Pi3](https://github.com/ska-la/kPad_i2c/wiki/images/img-2.jpg)

---

