# Goals
- Finish Where and Book commands
  - Where command:
    - JSON File
    - Opening local email application when clicking on instructor email to send an email
- Implement loading animation for all commands except for Go
- Test on different platforms (Windows, macOS, Linux)

# Roles

- Akrm: Finish last steps for Book command (slight errors in booking rooms)
- Nick: Continue building info from JSON file for Where command
- Elma: Linux testing of all commands; Work on opening local email app when accessing instructor email in Where command; Improve the Go command
- Rylan: Personal computer testing of all commands; Where command format adjustments; Finish Help command
- Natali: Create JSON file for Nick

# Accomplished Features
- FR1
  - 
- FR5
  -
- FR6
  - 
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
  - Tested on macOS and Windows (will test on Linux)
- NR4: Simple install in less than 5 clicks
  - Akrm

# Bug Management
1. Go Command: Case Sensitive
- The Go command was originally case-sensitive. If the user did not correctly input the name of the resource, the command would send an error to the terminal. 
- Fix: Implemented case-insensitive user input.
2. Help Command: Doesn't work without '--'
- The Help command originally only worked if the user pasted '--help'. 
- Fix: Implemented a feature that allows users to simply type 'help' to access the Help command. Both '--help' and 'help' works.
3. Book Command: Start and End time inputs are not restricted
- 
- Fix:
4. Book Command: Doesn't let you 'stop' the command
-
- Fix:

