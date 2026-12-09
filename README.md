# Weather Application — SwiftUI

A location-aware weather application built with SwiftUI. It demonstrates retrieving weather data, decoding API responses, and presenting current and forecast information in a native iOS interface.

## Features

- Use device location as an input to the weather experience.
- Search for a city.
- Retrieve and display weather information.
- Present current conditions and daily weather details.
- Show loading UI while data is being retrieved.

## Built With

- Swift
- SwiftUI
- CoreLocation
- URLSession / REST API networking
- Codable data models

## Project Structure

```text
WeatherApp-SwiftUI/
├── DataModels/       # Weather response and forecast models
├── NetworkManager/   # Networking and location support
├── ViewModel/        # Screen state and data coordination
└── Views/            # Weather, city, header and loading views
```

## Run Locally

1. Clone this repository.
2. Open `WeatherApp-SwiftUI.xcodeproj` in Xcode.
3. Select the app scheme and an iOS simulator or device.
4. Build and run.
5. Allow location access when prompted if you want to use device location.

## Security Note

A weather-service credential has previously been present in the source tree. Treat any credential committed to a public repository as exposed: revoke or rotate it with the provider if it is still active. Do not add replacement secrets to source control. Use a secure configuration or a backend proxy appropriate to the provider's restrictions.

## Engineering Follow-ups

- Move networking to structured concurrency where appropriate.
- Use typed errors and explicit loading / failure states.
- Avoid force-unwrapped URLs and error values.
- Add tests for response decoding and view-model behaviour.

## Screenshots

Screenshots are not included yet. Add captures from a real simulator run here when available.

## Repository

[Browse the source code](https://github.com/bharadwaj23456/Weather-Application)
