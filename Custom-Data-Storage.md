# What
- The game system is stored through the **CustomDataStorage package**. Data is stored in _Binary_ format, which fast and secure. See more in [GameData.cs](https://github.com/Laputa-Unity/unity-mobile-gamebase/blob/main/Assets/_Project/~ExtensionPackages/CustomDataStorage/Runtime/GameData.cs) script.
- [PlayerDataController.cs](https://github.com/Laputa-Unity/unity-mobile-gamebase/blob/main/Assets/_Project/Scripts/System/Controller/PlayerDataController.cs) is a MonoBehaviour script that manages, transfers, and displays all player data. Additionally, **PlayerDataController** automatically saves the data.
- All data is defined in the partial classes of [PlayerData.cs](https://github.com/Laputa-Unity/unity-mobile-gamebase/blob/main/Assets/_Project/Scripts/System/Data/PlayerData.cs).
# Advantage
## Debug

![image](https://github.com/Laputa-Unity/unity-mobile-gamebase/assets/52252046/765552bf-27a8-454c-8cb8-da5dc9a06573)
## View data

![image](https://github.com/Laputa-Unity/unity-mobile-gamebase/assets/52252046/0d8e1bd6-4be3-47ce-be1f-4d5ac8f0050a)


# Uses
- Create new data

```csharp
[Serializable]
public partial class PlayerData
{
     [SerializeField] private float newData;
}
```

- Save data manually
```csharp
PlayerDataController.Instance.SaveData()
```

- Load data manually
```csharp
PlayerDataController.Instance.LoadData()
```
