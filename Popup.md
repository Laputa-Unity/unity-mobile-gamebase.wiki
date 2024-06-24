# What
- The UI screens in the game will be considered as **popups**.
- For each popup, there will be a unique **prefab** and a **script** inherited from [Popup.cs](https://github.com/Laputa-Unity/unity-mobile-gamebase/blob/main/Assets/_Project/Scripts/System/Components/Popup.cs).
- **PopupController** has a camera and a canvas. The camera will display the UI elements in the canvas. When entering the game, the popups in **PopupConfig** will be instantiated in the canvas and can be displayed as needed.
- The display order of the popup layers will correspond to their arrangement in the config.
# Uses
## Create new popup
- You can create new **prefab in Canvas Enviroment** or copy existent popup prefab, then **attach script inherited Popup.cs** like image below:

![image](https://github.com/Laputa-Unity/unity-mobile-gamebase/assets/52252046/6e7dd17d-b09d-4ea1-ab7a-c94ff85d7132)

- Add popup to config

![image](https://github.com/Laputa-Unity/unity-mobile-gamebase/assets/52252046/b892cdbb-59b8-45fb-9870-4ca3e968772b)

## Show/Hide popup
- Show popup
```csharp
PopupController.Instance.Show<PopupInGame>();
```
- Hide popup
```csharp
PopupController.Instance.Hide<PopupInGame>();
```
- Hide all popup
```csharp
PopupController.Instance.HideAll();
```
- Get popup
```csharp
PopupController.Instance.Get<PopupInGame>();
```

