# Snake for Android

![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)

The classic Snake game as a native Android app, controlled by swiping.

I took an existing open-source Snake project, worked out how it functions and changed it. The assets come from that project.

## Features

- Swipe to steer; turning straight back into yourself is blocked
- A 12×21 field that scales with the screen width
- Matching sprites for head, tail and every corner of the body
- Sounds for eating and dying
- The best score is stored on the phone

## How it is built

| File | Role |
|---|---|
| `GameView.java` | Game loop, drawing, touch input, collisions and score |
| `Snake.java`, `PartSnake.java` | Movement, growth and the right sprite for each body part |
| `Apple.java`, `Grass.java` | Food and the background tiles |
| `MainActivity.java` | Screen setup and the start / game over dialog |

The game draws on a custom `View` with `Canvas` and updates every 100 ms. The best score is kept in `SharedPreferences`.

## Evaluation

- **Works well:** simple structure, and one class per game element.
- **Could be better:** `GameView` changes static fields of `MainActivity`, which ties the two together. Game rules and drawing also share one class, so the rules cannot be tested alone.

## Run it

Open the folder in Android Studio and run the `app` configuration. Minimum Android version: 4.1 (API 16).
