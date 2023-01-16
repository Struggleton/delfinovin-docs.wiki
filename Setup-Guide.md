# Setup Instructions

### Installing WinUSB
Firstly, let's setup WinUSB. WinUSB is a driver that allows applications to communicate with hardware. Delfinovin uses it to communicate with the Gamecube adapter and read controller inputs. We can use Zadig in order to install the WinUSB driver to use with the Gamecube adapter.

<img align="right" width="500" src="https://user-images.githubusercontent.com/17230330/212574757-2e3a3dc7-efd7-41e6-b775-b21fe93b0b1a.png">

1. Navigate to the [Zadig home page](https://zadig.akeo.ie/), and download the newest version of Zadig.
2. Once downloaded, open Zadig. In the Options tab, enable "List all Devices."
    * This should add all of the USB devices currently connected to the computer to the dropdown in the middle.
3. **Search for WUP-028 in the dropdown of devices.** When selected, it should have a USB ID of _0573 0337_ in the USB ID section.
    * If it doesn't show up, and you're using a **3rd party adapter, try to find a USB device with the ID from above.** The process is the same otherwise.
4. After selecting the device in the drop-down, **select WinUSB** from the right textbox, and click **"Replace Driver."** _Accept any system driver prompts that might come up._
    * This might take a while, be patient while it installs the driver.
<img align="right" src="https://user-images.githubusercontent.com/17230330/212575164-da58d0b0-8261-4751-b673-24eb9ff9048b.png">
5. It should come up with a dialog notifying you that it's finished installing after it completes. After getting this, you can close out of Zadig and move on to the next step.


