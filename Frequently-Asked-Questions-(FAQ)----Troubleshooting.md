## My controller isn't showing up in Delfinovin! Why?
If you've followed the setup guide, there are a couple of reasons why your controller might not be showing up in Delfinovin.

### The Gamecube Adapter/Controller is being used by another application.
* In order to read controller inputs from the adapter, Delfinovin takes exclusive control over the device. Similar applications such as Dolphin, Yuzu and other Gamecube controller remappers may be open and using the device. **Try closing them first and reopening Delfinovin.**

### You are using a more power demanding controlller.
* Some controllers such as the Raphnet Classic adapter, Phob or ProGCC require more power to use the controller. **Try plugging in both USB cords from the adapter to supply them with power. Also try swapping USB ports.**

### You are using a third-party / faulty adapter.
* Some adapters have issues reading controllers and properly sending data to the PC, even after setting them up through the guide. **If you are using a third party adapter with a PC mode, swap it to the Switch/Wii U mode and going through the setup process again.**

## Delfinovin is telling me I need to install .NET to run it. What is that?
Between versions v2.0 and v3.0, Delfinovin was rewritten to run under the .NET Core framework. **This is different from the .NET Framework that comes prepackaged with Windows.** The .NET Core framework is more modern, continues to receive feature and content updates from Microsoft and in the future, may allow Delfinovin to become cross-platform.

With this, you'll need to download and install the .NET 7 Runtime from Microsoft to run Delfinovin. You can do this either by navigating to [this link](https://dotnet.microsoft.com/en-us/download/dotnet/7.0), downloading either the x86 or x64 .NET Desktop Runtime installer OR clicking on the "Yes" button on the message box that comes up when first running Delfinovin and following the instructions to install it. After installing it, reopen Delfinovin.