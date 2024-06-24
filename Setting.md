# What
- [SoundController.cs](https://github.com/Laputa-Unity/unity-mobile-gamebase/blob/main/Assets/_Project/Scripts/System/Controller/SoundController.cs) is used to handle sound in game and configure sound settings through **SoundConfig.asset**.
- [VibrationController.cs](https://github.com/Laputa-Unity/unity-mobile-gamebase/blob/main/Assets/_Project/Scripts/System/Controller/VibrationController.cs) is used to handle vibration in game and configure vibration settings through **VibrationConfig.asset**.
- There are 2 types of sounds:
  - **Background music:** this is the sound of long music segments played continuously or repeated during gameplay.
  - **Effect sound:** this is the sound for effects. It's usually short and played when there is an interaction or effect happening in the game.
- Setting state can be changed by using observer through PlayerData.

# Uses
- To turn on/off music in setting:

``` csharp
Data.PlayerData.MusicState = true;
// or
Data.PlayerData.MusicState = false;
```

- To turn on/off sound in setting:

``` csharp
Data.PlayerData.SoundState = true;
// or
Data.PlayerData.SoundState = false;
```

- To turn on/off vibration in setting:

``` csharp
Data.PlayerData.VibrationState = true;
// or
Data.PlayerData.VibrationState = false;
```

- To play music:

``` csharp
SoundController.Instance.PlayBackground(SoundName.Introduction);
```

- To play sound fx:

``` csharp
SoundController.Instance.PlayFx(SoundName.Shoot);
```

- To vibrate:
```
VibrationController.Instance.HapticLight();
VibrationController.Instance.HapticMedium();
VibrationController.Instance.HapticHeavy();
```