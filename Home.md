# Welcome to the xinput_gamepad wiki!
xinput_gamepad is a package that handle a XInput controller inputs with FFI calls to Win32 API.

### Simple example:
Enable XInput:
```dart
XInputManager.enableXInput();
```
Init and map the controller:
```dart
final Controller controller = Controller(index: 0);
controller.buttonsMapping = {
  ControllerButton.A_BUTTON: () =>
      print("Controller $controllerIndex - Button A"),
  ControllerButton.B_BUTTON: () =>
      print("Controller $controllerIndex - Button B"),
  ControllerButton.X_BUTTON: () =>
      print("Controller $controllerIndex - Button X"),
  ControllerButton.Y_BUTTON: () =>
      print("Controller $controllerIndex - Button Y"),
};

//Start to listen inputs
controller.lister();
```
You can get the indexes of the available/connected controllers with:
```dart
ControllersManager.getIndexConnectedControllers();
```

See all the examples:
| Name | Description |
|------|-------------|
| [console](https://github.com/LuanRoger/xinput_gamepad/tree/main/examples/console) | Get controller inputs and show what button is pressed. |
| [flutter_windwos](https://github.com/LuanRoger/xinput_gamepad/tree/main/examples/flutter_windows) | Shows what button is pressed in each connected controller and the thumbs and triggers variation. |

## Wiki Sections
1. [Instalation](https://github.com/LuanRoger/xinput_gamepad/wiki/2.-Instalation)
2. [XInputManager](https://github.com/LuanRoger/xinput_gamepad/wiki/3.-XInputManager)
3. [Controller](https://github.com/LuanRoger/xinput_gamepad/wiki/4.-Controller)
4. [Controller-enum's](https://github.com/LuanRoger/xinput_gamepad/wiki/4.1-Controller-enum's)
5. [ControllersManager](https://github.com/LuanRoger/xinput_gamepad/wiki/5.-ControllersManager)

## Links
- [Win32 Dart](https://github.com/timsneath/win32)