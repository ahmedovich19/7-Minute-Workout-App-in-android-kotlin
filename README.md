<span align="center"><img align="center" height="500" width="200" src="./workout_1.png"/></span>
<span align="center"><img align="center" height="500" width="200" src="./workout_2.png"/></span>
<span align="center"><img align="center" height="500" width="200" src="./workout_3.png"/></span>
<span align="center"><img align="center" height="500" width="200" src="./workout_4.png"/></span>
<span align="center"><img align="center" height="500" width="200" src="./workout_5.png"/></span>
<span align="center"><img align="center" height="500" width="200" src="./workout_6.png"/></span>
<span align="center"><img align="center" height="500" width="200" src="./workout_7.png"/></span>
<span align="center"><img align="center" height="500" width="200" src="./workout_8.png"/></span>

**7-Minute Workout App** is a complete, modern Android fitness application built with **Kotlin** and **Jetpack Compose**.  
It guides users through a scientifically proven 7-minute high-intensity workout with rest intervals, voice guidance, visual timers, BMI calculator, and workout history — all in a beautiful, easy-to-use interface.

**Features**

* **Main Screen**  
  – App logo + 3 large buttons:
    1. **Start Workout**
    2. **History**
    3. **BMI Calculator**

* **Rest Screen**  
  – Large circular progress timer (starts at **10 seconds**)  
  – Text inside circle: “Get Ready” + remaining seconds  
  – Below: “Next: Jumping Jacks” (name of upcoming exercise)

* **Exercise Screen** (10 exercises total)  
  – Full-screen exercise image/GIF at the top  
  – Exercise name in bold  
  – **Text-to-Speech (TTS)** automatically speaks the exercise name  
  – Circular countdown timer (default **30 seconds** per exercise)  
  – Smooth transition to next rest → exercise cycle

* **Finish Screen**  
  – “Workout Completed!” title  
  – Large green checkmark inside a circle  
  – “Congratulations! You’ve completed today’s workout”  
  – **Finish** button → returns to Main Screen  
  – Workout automatically saved to history with date & time

* **BMI Calculator**  
  – Top bar with back arrow  
  – Radio buttons: **Metric Units** ↔ **US Units**  
  – **Metric**: Weight (kg) + Height (cm)  
  – **US**: Weight (lb) + Height (Feet & Inches)  
  – Instant BMI result + category (Underweight, Normal, Overweight, Obese)

* **History Screen**  
  – Clean table/list of all completed workouts  
  – Shows: Date, Time, and “Completed” status  
  – Sorted chronologically (newest first)

**App Flow**

1. **Main Screen** → Tap **Start**
2. **Rest Screen** (10s) → Auto proceeds
3. **Exercise 1** (30s) → Rest (10s) → Exercise 2 → … → Exercise 10
4. **Finish Screen** → Auto-saves → Tap Finish → Back to Main
5. **Main → BMI Calculator** → Choose units → Enter values → See result
6. **Main → History** → View all past completed workouts

**Tech Stack**

* **Language**: Kotlin
* **UI Framework**: Jetpack Compose
* **Architecture**: MVVM with StateFlow / LiveData
* **Navigation**: Jetpack Navigation Compose
* **Text-to-Speech**: Android TTS Engine (speaks exercise names)
* **Local Storage**: Room Database (for workout history)
* **Timers**: Coroutines + Countdown logic
* **Design System**: Material 3 (vibrant colors, circular indicators, smooth animations)
