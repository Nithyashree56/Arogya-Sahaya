# Arogya-Sahaya
Arogya-Sahaya Local is a healthcare Android app developed using Kotlin. It helps users manage medicines, set reminders, track basic health details, and access emergency support. The app is designed with a simple interface to help elderly and non-technical users maintain better healthcare and medicine schedules easily.
Arogya-Sahaya Local - Healthcare Assistant App
How to Build & Run in Android Studio
Prerequisites
Android Studio Hedgehog (2023.1.1) or newer
JDK 17
Android SDK API 24+
Physical Android device or Emulator
Steps
Open the project
Launch Android Studio
Click File → Open
Select the ArogyaSahaya project folder
Click OK
Wait for Gradle Sync
Android Studio will download dependencies
Wait until “Gradle Sync Finished”
Run the App
Connect Android phone with USB debugging enabled
OR use Android Emulator
Click the green ▶️ Run button
Select device and click OK
If Build Fails
Go to File → Sync Project with Gradle Files
Then Build → Clean Project
Then Build → Rebuild Project
App Features
Feature	Description
💊 Medicine Reminder	Add medicines with dosage and reminder timings
📋 Health Tracker	Store BP, heart rate, and health records
🚨 SOS Emergency	Emergency support button for quick help
📅 Health Camps	View local health camp schedules
💾 Database Storage	Save medicine details using Room Database
Project Structure
app/src/main/
├── java/com/example/arogya_sahaya_project/
│   ├── MainActivity.kt              ← Home screen
│   ├── AddMedicineActivity.kt       ← Add medicine form
│   ├── database/                    ← Room database files
│   │   ├── Medicine.kt
│   │   ├── MedicineDao.kt
│   │   └── AppDatabase.kt
│   ├── reminder/                    ← Notification reminder system
│   │   ├── ReminderReceiver.kt
│   │   └── AlarmHelper.kt
│   └── health/                      ← Health tracker features
│
└── res/
    ├── layout/                      ← XML UI layouts
    │   ├── activity_main.xml
    │   └── activity_add_medicine.xml
    ├── drawable/                    ← Icons & backgrounds
    ├── values/                      ← Colors, strings, themes
    └── mipmap/                      ← App launcher icons
