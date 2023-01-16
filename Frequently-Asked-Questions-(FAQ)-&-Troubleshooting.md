<img align="right" width="500" src="https://user-images.githubusercontent.com/17230330/212572054-d7bc91db-8fa8-497d-9860-df6ab586126a.png">

## What is Delfinovin? Why should I use it?
**Delfinovin is an application written to allow for the use of Gamecube controllers on the Windows platform.** It creates virtual Xbox controllers to be used in most, if not all modern games and is written with compatibility in mind, supporting **most if not all standard Gamecube adapters**. Delfinovin is **extremely low latency** and **provides a number of settings** to adjust and modify the user experience. It also has features such as **input remapping**, a fighting game-esque **input display** and **input recording/playback** features to record, save and playback input sequences.

## My controller isn't showing up in Delfinovin! Why?
If you've followed [the setup guide](https://github.com/Struggleton/delfinovin-docs/wiki/Setup-Guide), there are a couple of reasons why your controller might not be showing up in Delfinovin.

### The Gamecube Adapter/Controller is being used by another application.
* In order to read controller inputs from the adapter, Delfinovin takes exclusive control over the device. Similar applications such as Dolphin, Yuzu and other Gamecube controller remappers may be open and using the device. **Try closing them first and reopening Delfinovin.**

### You are using a more power demanding controlller.
* Some controllers such as the Raphnet Classic adapter, Phob or ProGCC require more power to use the controller. **Try plugging in both USB cords from the adapter to supply them with power. Also try swapping USB ports.**

### You are using a third-party / faulty adapter.
* Some adapters have issues reading controllers and properly sending data to the PC, even after setting them up through the guide. **If you are using a third party adapter with a PC mode, swap it to the Switch/Wii U mode and going through the setup process again.**

## Delfinovin is telling me I need to install .NET to run it. What is that?
Between versions v2.0 and v3.0, Delfinovin was rewritten to run under the .NET Core framework. **This is different from the .NET Framework that comes prepackaged with Windows.** The .NET Core framework is more modern, continues to receive feature and content updates from Microsoft and in the future, may allow Delfinovin to become cross-platform.

With this, you'll need to download and install the .NET 7 Runtime from Microsoft to run Delfinovin. You can do this either by navigating to [this link](https://dotnet.microsoft.com/en-us/download/dotnet/7.0), downloading either the x86 or x64 .NET Desktop Runtime installer OR clicking on the "Yes" button on the message box that comes up when first running Delfinovin and following the instructions to install it. After installing it, reopen Delfinovin.

## I can't run in game / my sticks are jittering a lot!
Since Gamecube controllers use a different stick cutout compared to modern controllers (Octagons instead of Circles), the sticks do not reach as far compared to those controllers. That can cause issues when we map the sticks to an Xbox controller in the background. While Delfinovin has been changed to automatically use more appropriate values, **this still may cause issues on rectangle-based controllers, such as the Smashbox or B0XX controllers.**
* To remedy this, try going into the controller settings and **changing the Left and Right Stick range values to be lower.** You can also have Delfinovin gather these range values for you by calibrating your controls sticks. **Open the controller menu and select "Calibrate Control Sticks" and follow the instruction prompts that appear.**

Jittery sticks are caused by small microscopic movements on the control sticks. Because the hardware can pick up these micro movements, they can cause issues with characters moving around, **even when the stick is supposed to be in a neutral position.**
* You can fix this by going into the controller settings and **applying a larger Left/Right stick deadzone value.** A deadzone for controllers is a area in the center of the stick where no input will be received. By increasing this value, Delfinovin will ignore those micro-movements in the center of the stick and only accept values that go outside of the deadzone.

## Why is this application named Delfinovin?
In Super Mario Sunshine, a game on the Gamecube, the main locale the game takes place on is an island called Isle Delfino. Delfino is the french word for "Dolphin," which is the code name for the Gamecube. "Vin" in Dutch is the word for 'fin,' which is what dolphins use to control their movements in the water, just like how this application can be used to control Gamecube controllers on PC. Dolphin-fin!

## I like what you're doing here/I'd like to use this in my event/How can I support this project?
Thanks! Check out the [contributing page of this Wiki](https://github.com/Struggleton/delfinovin-docs/wiki/Contributing-&-Event-Info) for more info on how you can contribute!