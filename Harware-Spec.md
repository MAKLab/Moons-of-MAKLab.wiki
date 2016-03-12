# Rover hardware

* Robotic Base/Chassis
  * Skid steer 2-wheel, 4-wheel or tracked base with independent gearmotors for each side.
  * Pan/tilt servos (standard hobby servos)
    * [Towerpro 9G servos](http://www.ebay.co.uk/itm/like/361484946396) and this [Thingiverse design](http://www.thingiverse.com/thing:350229)
    * [Towerpro MG90](http://www.ebay.co.uk/itm/4PCS-MG90S-Tower-Pro-Metal-Gear-Micro-Servo-For-Futaba-JR-Helicopter-Boat-Car-/262314311380?hash=item3d1326bed4:g:uZIAAOSwB4NW1UxJ) has metal gears instead of plastic, so a little heavier duty.
* Raspberry Pi
  * Raspberry Pi [Model 3 B](https://shop.cyntech.co.uk/collections/pi3/products/rasberry-pi-3-model-b), which saves you buying a WiFi dongle and gives the most processing power
  * [Raspberry Pi Camera Module](http://www.rapidonline.com/electronic-components/raspberry-pi-rpi-standard-camera-board-73-6045)
    * USB Web Cam as an alternative, though would require adapted code. Still investigating which works best.
  * [WiFi dongle](https://shop.cyntech.co.uk/collections/raspberry-accessories/products/wireless-usb-11n-nano) see [this link for full list of compatible WiFi adapters](http://elinux.org/RPi_USB_Wi-Fi_Adapters).
  * microSD card, [link for compatibility list](http://elinux.org/RPi_SD_cards)
* Electronics
  * [Arduino Nano](http://www.rapidonline.com/electronic-components/arduino-nano-a000005-board-v3-73-4448) (could be substituted for another model of Arduino)
  * Motor driver
    * [L293D](http://www.rapidonline.com/electronic-components/st-stepper-motor-control-driver-l293d-82-0192) (capable of 2 motors at 1.2A peak)
    * [L298N](http://www.rapidonline.com/electronic-components/st-l298n-dual-full-bridge-driver-82-0202) alternative which can handle 3A Output.
    * For larger robots which require higher power motor drivers further research is required.
* Power supply
  * LiPo Battery
  * [BEC](http://www.hobbyking.co.uk/hobbyking/store/__767__766__SBEC_UBEC_Regulator-SBEC_UBEC.html) ([What is a BEC](http://www.rcpowers.com/community/threads/info-whats-a-bec-and-why-its-required.1818/))

NB Links provided are indicative only may not represent best price/supplier.