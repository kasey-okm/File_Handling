# File Handling and Exception Handling Assignment

## Overview

This Python program demonstrates how to:
- Read the contents of a user-specified file.
- Modify the contents (by converting all text to uppercase).
- Write the modified contents to a new file.
- Handle errors gracefully if the file does not exist or cannot be read.

## Usage Instructions

1. **Ensure you have Python installed**  
   This script requires Python 3.x.

2. **Prepare a text file**  
   Place a text file (e.g., `example.txt`) in the same directory as this script or provide the full path when prompted.

3. **Run the script**  
   Open your terminal, navigate to the script's directory, and run:
   ```
   python file_handling_assignment.py
   ```

4. **Follow the prompt**  
   When asked, enter the filename you wish to read (e.g., `example.txt`).

5. **Check the output**  
   If successful, a new file named `modified_<yourfilename>` will be created in the same directory, containing the uppercase version of the original file's content.

## Error Handling

- If the file does not exist, you will see:  
  `Error: The file '<filename>' does not exist.`
- If the file cannot be read for another reason, you will see:  
  `Error: Could not read the file '<filename>'.`

## Example

```
Enter the filename to read: example.txt
Modified content written to modified_example.txt
```

---

Feel free to modify the code to change how the file is processed!
