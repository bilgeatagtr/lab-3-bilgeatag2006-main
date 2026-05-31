[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/pB-6ao-M)
## Lab 3: Variables & Scope — Program State Tables

Complete the exercise in `Lab3-Task1`. The folder contains a `Program.cs` with clear instructions at the top comment.

### Folder structure
```
Lab-3/
├── Lab3-Task1/
│   ├── Program.cs
│   └── Lab3-Task1.csproj

```

### What you will do
You must **work by hand first**, then use the C# program to verify your answers:

1. **Read the instructions** in the `Program.cs` file carefully
2. **Work by hand** to trace program state:
   - Create state tables on paper for each exercise
   - Track variables, reassignment, expression evaluation order, and block scope
   - Fill in state values at each checkpoint
3. **Edit the `Program.cs`** to fill in the tuple literals with your hand-calculated state values
4. **Run the program** to verify your hand work matches the computer's calculations
5. **You are done** when all equality checks print "True"

- Do not add new files. Only edit the `Lab3-Task1/Program.cs` file.
- The C# code is for verification only - the learning happens when you trace program state by hand.

## Choose how you want to work

You can complete the lab in any of the three ways below.

### Option A: Clone with Git and work locally
1. Install the prerequisites: .NET 8 SDK, Git, and a code editor (VS Code recommended).
2. Clone your repository. Run the following commands in your terminal:
```bash
git clone <your-repo-url>
cd <your-repo-folder>
```
3. Open the folder in your editor.
4. Run the exercise and make changes:
   - From inside the task folder. When your terminal is in the lab's main folder, first run:
     ```bash
     cd Lab3-Task1
     dotnet run
     # edit Program.cs, then run again
     ```
   - Or from the lab's main folder using project targeting:
     ```bash
     dotnet run --project Lab3-Task1
     ```
5. Save, commit, and push. When your terminal is in the lab's main folder, run:
```bash
git add Lab3-Task1/Program.cs
git commit -m "Complete Lab 3 task"
git push origin main
```

### Option B: Download ZIP, work locally, then paste changes into GitHub
1. On your repository page, click Code > Download ZIP.
2. Extract the ZIP and open the folder in your editor.
3. Run and edit locally. When your terminal is in the lab's main folder, run:
```bash
cd Lab3-Task1
dotnet run
# edit Program.cs, then run again
```
4. When finished, go back to your repository in the browser.
5. For the task file (`Lab3-Task1/Program.cs`):
   - Open the file on GitHub.
   - Click the pencil icon to edit.
   - Paste the contents from your local `Program.cs`.
   - Add a short commit message and click Commit changes.


- Or from the lab's main folder: `dotnet run --project Lab3-Task1`
- Optional build step: `dotnet build` (run from the lab's main folder)

## What to submit
- Ensure the `Program.cs` file is updated and committed to your repository.
- Verify the changes are visible on GitHub under `Lab3-Task1`.
- Your submitted code should contain the tuple literals that match your hand-calculated state values.

## Task Details

### Lab3-Task1: Variables & Scope — Program State Tables
- **Method**: Trace program state by hand using state tables for each exercise
- **Process**: Work through 8 exercises covering variables, reassignment, expression evaluation order, and block scope on paper
- **Verification**: Run the program to confirm your hand-calculated state values match C#'s execution through tuple equality checks
- **Success**: All equality checks should print "True" when your paper work matches the program state







