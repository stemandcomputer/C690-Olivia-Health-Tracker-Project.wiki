Developer Documentation

This page is for developers working on the Olivia Health Tracker Console App. It explains how the project is structured, how the code works, and how to add or test new features.

## Project Overview

This is a .NET 8 console app that lets users log medications, track symptoms, set appointment reminders, and view a summary dashboard. The app runs in the terminal and stores data in memory (Lists).

## Folder & File Structure


/OliviaHealthTracker                // main app folder

  - Program.cs                     // main app logic and UI prompts

  - OliviaHealthTracker.csproj    // Project file for .NET build configuration

README.md                        // basic project info

.gitignore                      // Files and folders ignored by Git


## Main Classes

- **Medication**: name, dose, time taken
- **Appointment**: date, time, doctor/location
- **Symptom**: description, time, severity (1-5)
- **ReminderScheduler**: handles appointment and med reminders
- **Reporter**: analyzes logs for patterns (e.g. most frequent symptoms)

All of these are in `Program.cs` for now.



## How the App Works

Everything starts in `Main()`.

User sees 4 main options:
1. Log medication
2. Set appointment reminder
3. Track symptom
4. View dashboard

Each option is its own function. The results are stored in lists like `List<Medication>`.



## Running the App

If you're using GitHub Codespaces:

cd OliviaHealthTracker
dotnet run


If you're local:
- Make sure .NET 8 SDK is installed.
- Run `dotnet run` in the project folder.



## Testing

There are tests for:
- File saving (FileSaver)
- ReminderScheduler logic
- Reporter logic (like busiest symptom)

Run tests with:

dotnet test




