# Welcome to AHKontroller (With XInput)!

This is a utility & usables repo with many cool things!

## Utilities

### XInputTester (XIT) : Basic Controller Tester (With XInput)!

- Full GUI with XInput keys & Sticks with drift detection!
- Detection of new & disconnected controllers
- Deprecated, will not be updated. Use XIGUI_Tester.ahk for a more updated edition.

### JoyToMouse (JTM) : Control your mouse using XIController.

- Sensitivity Control (inside the code for now)
- Scrolling with Left Stick
- Left Click with Right Shoulder & Bumper
- Right Click with Left Bumper & A Key (Some controllers have buttons on the back)
- Some deadzone control but will be updated LATER

### JoyToMinecraft (JTMC) : Convert Controller Input to Keyboard Input + Mouse!

- More info on the file, is mainly for EaglerCraft where Sprint is R.
- A to Jump, B to Shift. Y for Inventory. More inside the file!
- Check the Releases Tab on the right.

## Libraries

### XIController (XIC) : Easy Controller management with one class!

- Function to auto find first controller: FindController()
- Use XInput Indexes to create: XIController(FindController())
- Use Get() to get an object with many keys: joy.Get().KeyA

### XIControllerB (XICB) : Easy Controller management, WITHOUT the class!

- All functions changed to require an id.

### XIGUI : XInputTester using XIController.

- Im new to these types of libraries so please excuse my terrible code

### XICMap : Easy Controller Mapping to keyboard & mouse.

- Easily make mappings in-code.
- WIP. Star for updates!

made with <3 by Sunghwan1234
