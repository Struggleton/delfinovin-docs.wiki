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

### Installing the .NET Core Framework
Next, we need to install the .NET 7 Framework. This is different from the .NET Framework included with Windows. For more information why this is required, check the [FAQ and Troubleshooting page](https://github.com/Struggleton/delfinovin-docs/wiki/Frequently-Asked-Questions-(FAQ)-&-Troubleshooting) in this wiki.

1. Download the [.NET 7 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) from the download page, downloading either the x86 or x64 based on what your computer is running.
    * You can also open Delfinovin and it will prompt you if you'd like it to download the installer for you.
2. Run the installer and follow the instructions to install .NET 7.

<img align="right" width="600" src="https://user-images.githubusercontent.com/17230330/212576301-0c91b54e-f82f-46c7-a2f4-c374186ffbfd.png">

### Installing ViGEmBus
Finally, we need to install ViGEmBus. ViGEm is a library Delfinovin uses to create virtual Xbox controllers that can be used in games.

1. Navigate to [ViGEm's releases page](https://github.com/ViGEm/ViGEmBus/releases/latest) and download the latest version of the software.
    * You can also open Delfinovin and it will prompt you if you'd like it to download and run the installer for you.
2. Run the installer and follow the instructions to install ViGEmBus.
    * ViGEmBus might ask you to restart your PC to finalize the installation. If it does, restart your computer and come back to the guide.

# After the Steps
Delfinovin should now work to read your controllers and create Xbox controllers you can use in game. You should also be able utilize Delfinovin's various features, such as [input recording](https://github.com/Struggleton/delfinovin-docs/wiki/Input-Recording), [button remapping](https://github.com/Struggleton/delfinovin-docs/wiki/Button-Remapping), [mappable hotkeys](https://github.com/Struggleton/delfinovin-docs/wiki/Hotkeys) and [input display](https://github.com/Struggleton/delfinovin-docs/wiki/Input-Display) now as well. Check out the other pages on this wiki for information on those features. If it doesn't check out the [FAQ & Troubleshooting page](https://github.com/Struggleton/delfinovin-docs/wiki/Frequently-Asked-Questions-(FAQ)-&-Troubleshooting) for more information you can use to try and fix it.
