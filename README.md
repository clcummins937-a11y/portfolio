# CS-210 Project Three: Corner Grocery Item Tracker

## Project Summary
The Corner Grocery Item Tracker is a C++ application designed to analyze text-based daily sales logs. The program reads an input file containing a list of items purchased throughout the day, counts the frequency of each item, and allows users to look up item quantities, view a complete frequency list, or display a text-based histogram. 

This project demonstrates proficiency in object-oriented programming, file input/output (I/O) operations, data structures (specifically `std::map`), and creating clean, user-friendly command-line interfaces.

## Features
* **Individual Item Lookup:** Search for a specific item to see how many times it was purchased.
* **Complete Frequency List:** Displays all unique items tracked along with their total numeric counts.
* **Histogram Display:** Generates a visual text-based bar graph using asterisks (`*`) to represent item frequencies.
* **Data Backup:** Automatically writes the processed frequency data to a `frequency.dat` file upon execution for safe data retention.

---

## Reflection

### 1. What did you do particularly well?
I successfully implemented a robust file-reading loop that accurately parses the input text without skipping data. Utilizing a `std::map<std::string, int>` allowed for highly efficient, $O(\log n)$ search and insertion times, ensuring the program runs smoothly even with larger datasets. The formatting of the terminal menu and the histogram generation also provides a clean user experience.

### 2. Where could you improve or enhance your code?
If I were to expand this project, I would implement **case-insensitivity processing** so that searching for "spinach", "Spinach", or "SPINACH" yields the same accurate result. Additionally, adding more comprehensive input validation for the user menu would prevent crashes if a user accidentally enters a string instead of an integer.

### 3. Which pieces of code did you find most challenging, and how did you overcome them?
Managing file paths and dealing with file streams returning `0` counts initially proved challenging. I overcame this by implementing strict file opening verification checks (`if (!file.is_open())`) and utilizing standard debugging steps within my IDE to verify that the working directory aligned perfectly with where `CS210_Project_Three_Input_File.txt` was located.

### 4. What tools or resources did you find most helpful?
* The **C++ Standard Template Library (STL) Documentation** for understanding map modifiers and iterators.
* Standard IDE debugging tools to step through the file-reading loop line by line to verify data insertion
