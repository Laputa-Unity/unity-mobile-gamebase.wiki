# What
- **Sound controller** is used to handle sound in game.
- There are 2 types of sounds:
  - **Background music:** this is the sound of long music segments played continuously or repeated during gameplay.
  - **Effect sound:** this is the sound for effects. It's usually short and played when there is an interaction or effect happening in the game.

![image](https://github.com/Laputa-Unity/unity-mobile-gamebase/assets/52252046/01b3c1a8-3cbc-400e-997e-6228162e8e16)

# Usages
- To turn on/off music in setting:

``` csharp
Data.FxSoundState = true;
// or
Data.BgSoundState = false;
```

- To turn on/off sound in setting:

``` csharp
Data.FxSoundState = true;
// or
Data.FxSoundState = false;
```

- To play music:

``` csharp
SoundController.Instance.PlayBackground(SoundName.Introduction);
```

- To play sound fx:

``` csharp
SoundController.Instance.PlayFx(SoundName.Shoot);
```