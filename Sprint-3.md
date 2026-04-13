# Goals
- Finish Where and Book commands
  - Book command:
    - Fix current bugs with timeouts, room selection, etc.
  - Where command:
    - JSON file for building information
    - Opening local email application when clicking on instructor email to send an email
- Implement loading animation for all commands except for Go
- Test on different platforms (Windows, macOS, Linux)

# Roles

- Akrm: Finished the Book command (bug management, any additional features)
- Nick: Continued building info from JSON file for Where command; Updated flags
- Elma: Linux testing of all commands; Worked on opening local email app when accessing instructor email in Where command; Improved the Go command with better organization
- Rylan: Windows testing of all commands; Where command format adjustments; Updated the Help command
- Natali: Created a JSON file for Nick; Restructured the Where command for better clarity

- All: Worked on pull requests from other members, attended all meetings (lab and online), completed individual and group assignments

# Accomplished Features
- FR1: Help Command
  - Rylan, Akrm
- FR5: Where command returns address of buidlings
  - Nick, Natali
- FR6: Where command returns Instructor offices
  - Nick
- FR10: Where command returns locations of on campus restaurants
  - Akrm
- FR13: Allows Querying data
  - Nick (Where command)
- FR14: Title Screen proving that program is running
  - Rylan
- FR15: Closing program screen proving program is dune running
  - Rylan

- NR1: Run on all platforms
  - All
- NR2: Results in at average 15 seconds
  - All
- NR3: Run on users' device 
  - All
  - All commands run on macOS, Windows, and Linux machines.
- NR4: Simple install in less than 5 clicks
  - Akrm
  - EXTRA: Implemented warrior-bot as a Python library!

# Bug Management
1. Go Command: Case Sensitive
- Fix: Implemented case-insensitive user input.
- Managed by: Elma
2. Help Command: Doesn't work without '--'
- Fix: Implemented a feature that allows users to simply type 'help' to access the Help command. Both '--help' and 'help' works.
-  Managed by: Rylan
3. Book Command: Start and End time inputs are not restricted
- Fix: Restricted the Start and End time inputs.
- Managed by: Akrm
4. Book Command: Doesn't let you 'stop' the command
- Fix: Implemented a Ctrl+C message displayed to the user to allow them to stop the command.
- Managed by: Akrm
5. Book Command: Times out on room selection
- Fix: Adjusted timeout and patched the issue on Linux.
- Managed by: Akrm
6. Where Command: Incorrect flags
- Fix: Implemented the correct flags (although functional, this may cause confusion to users)
- Managed by: Nick

