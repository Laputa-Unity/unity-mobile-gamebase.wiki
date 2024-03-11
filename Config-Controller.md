# What
- **Config controller** is used to store and access data in game.

![image](https://github.com/Laputa-Unity/unity-mobile-gamebase/assets/52252046/848e3d33-df7f-403d-a49b-3693b7fc2d2c)

# Usages

- Example: Unlock all skins in shop.

``` csharp
ConfigController.Instance.ItemConfig.UnlockAllSkins();
```

- Example 2: Get sound by type.

``` csharp
ConfigController.Instance.SoundConfig.GetSoundDataByType(SoundName.Background);
```