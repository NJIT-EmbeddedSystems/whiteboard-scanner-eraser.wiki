* Prior to connecting the driver's switch leads to the pi, we need to check the current flowing through the switch (I can do it or we can have the circuits team do it). Multiple forums and sites are saying you can only draw a maximum 16mA from one pin and 50mA from all pins. If the current draw is too much for the pi, we can control the driver with a relay instead of directly connecting it to the pi. 
  * A relay is a type of switch that allows us to use a small draw to control the flow of a larger current that would normally be unsafe for the pi. More info can be found here: https://components.omron.com/us-en/products/basic-knowledge/relays 

* gpiozero library: 
  * Installation: https://pypi.org/project/gpiozero/
  * Github documentation: https://github.com/gpiozero/gpiozero
  * Library Usage Help: https://gpiozero.readthedocs.io/en/stable/recipes.html#

* Testing using Mock Pins:
  * Due to the unavailability of a Rasberry Pi for testing, we are going to use a mock pin factory to try to simulate the functionality of the code until proper testing is possible.
  * GPIO Zero mock pins documentation: https://gpiozero.readthedocs.io/en/stable/api_pins.html#mock-pins