# LyoPRONTO for iOS

A SwiftUI app that simulates pharmaceutical freeze-drying (lyophilization) on an iPhone or iPad. All calculations run on the device. Built at Purdue University, 2022 to 2023.

**[Get LyoHUB on the App Store](https://apps.apple.com/us/app/lyohub/id6447523481)**, the Purdue University app that includes LyoPRONTO.

## What it does

- **Freezing calculator:** models product temperature over time through cooling, crystallization, and solidification.
- **Primary drying calculator:** models heat and mass transfer in a vial to estimate temperature, sublimation, and drying time.
- **Design space generator:** runs the drying model across chamber pressures and shelf temperatures.
- **Results:** charts and tables, saved history with Core Data, and CSV export.

## Code layout

| Folder | Contents |
|---|---|
| `LyoPronto/Services/CalculationService` | Simulation code, including a secant-method solver |
| `LyoPronto/Models` | Inputs and outputs for each calculator |
| `LyoPronto/ViewModels` | State and validation between the views and calculators |
| `LyoPronto/Views` | SwiftUI screens and Swift Charts graphs |
| `LyoPronto/CoreData` | Saved runs and history |

## Run it

Open `LyoPronto.xcodeproj` in Xcode and run the app on iOS 16 or later. Xcode fetches SwiftTabler and SwiftSideways through Swift Package Manager.

## Background

The models follow [LyoPRONTO: an Open-Source Lyophilization Process Optimization Tool](https://link.springer.com/article/10.1208/s12249-019-1532-7) (Shivkumar et al., 2019), which was originally written in Python.

The code here is from June 2023 and is not actively maintained. Later App Store releases may include features and data handling that are not in this repository.
