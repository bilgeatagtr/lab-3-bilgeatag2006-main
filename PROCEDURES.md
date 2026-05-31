## LAB 3 PROCEDURES

This document explains how to work on Lab 3 and submit your work. Lab 3 consists of one exercise in `Lab3-Task1`.

### Prerequisites
- .NET 8 SDK installed
- Git installed (if using the Git workflow)
- A code editor (VS Code recommended)

## Workflows

### Option A: Clone with Git and work locally
1. Clone your repository and open it in your editor. Run the following commands in your terminal:
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```
2. Run the task from the lab's main folder or inside the task folder. When your terminal is in the lab's main folder, run:
```bash
dotnet run --project Lab3-Task1
```
3. **Work by hand first**, then edit the `Program.cs` file:
   - **Read** the instructions at the top of the `Program.cs` file
   - **Create state tables on paper** for each of the 8 exercises
   - **Fill in the tuple literals** in the Console.WriteLine statements with your hand-calculated state values
   - **Run the program** to verify your hand work matches the computer's output (all equality checks should print "True")
4. Commit and push your changes. When your terminal is in the lab's main folder, run:
```bash
git add Lab3-Task1/Program.cs
git commit -m "Complete Lab 3 task"
git push origin main
```

### Option B: Download ZIP, work locally, then paste into GitHub
1. Download the repository ZIP from the Code menu on GitHub and extract it.
2. Open the folder in your editor.
3. Work by hand first, then edit and run locally. When your terminal is in the lab's main folder, run:
```bash
cd Lab3-Task1
dotnet run
# Create state tables on paper for the 8 exercises
# Fill in Program.cs with your hand-calculated tuple literals, then run again to verify
```
4. When done, open your repository in the browser. For the `Program.cs` in `Lab3-Task1`:
   - Open the file, click the pencil icon, paste your updated code, and commit the change.


## Running and building
- From a task folder: `dotnet run`
- From the lab's main folder: `dotnet run --project Lab3-Task1`
- Optional: `dotnet build` to check compilation for all projects (run from the lab's main folder)

## What to edit
- Only edit this file:
  - `Lab3-Task1/Program.cs`

## What to submit
- Ensure the `Program.cs` file is committed and pushed to your repository. Double check by refreshing the repository in your browser and checking that the file is updated.
- Verify on GitHub that your changes are present in `Lab3-Task1`.
- Your submitted code should contain the tuple literals that match your hand-calculated state values.

## Important: Hand Work First
The key to success in this lab is **working by hand first**:

1. **Lab3-Task1 (Variables & Scope)**: Create state tables on paper for all 8 exercises, tracing variable values through assignment, reassignment, expression evaluation, and block scope before coding

The C# program is your verification tool - you're done when all equality checks print "True", confirming your hand-calculated state values match the program execution.


