# TurboGarázs 2.0 – régebbi Visual Studióhoz

**Technológia:** Windows, WPF, .NET Framework **4.7.2**, C# **7.3**. Nem kell .NET 8!

## Megnyitás
1. Visual Studio 2017 (15.7+), 2019 vagy 2022 alkalmazásban nyisd meg a **TurboGarazs.sln** fájlt.
2. Legyen telepítve a **.NET desktop development** munkaterhelés és a **.NET Framework 4.7.2 Targeting Pack**.
3. F5 a program futtatásához.
4. A **TurboGarazs.slnx** is megmaradt, de ezt a régebbi Visual Studio verziók nem tudják megnyitni. Használd a `.sln` fájlt!

## Tartalom
- MainWindow, AdatlapWindow, MuhelyWindow: 3 WPF ablak.
- Models/Jarmu.cs, Auto.cs, Motor.cs: 3 modell, öröklődés.
- Nincs újabb C# nyelvi elem; a forrás C# 7.3-mal kompatibilis.
- Nincs Window.Resources, Style, Setter, ControlTemplate és DataTemplate.

**Tanulói változat:** a TODO jelzésekhez kell megírni a megoldást.
