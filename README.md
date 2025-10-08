# Advent of Code 2024 - Day 4: Ceres Search

## Problem Description

This is a solution to the Advent of Code 2024 Day 4 challenge: "Ceres Search".

### The Challenge
You need to find all occurrences of the word "XMAS" in a word search grid. The word can appear:
- Horizontally (left to right or right to left)
- Vertically (top to bottom or bottom to top)
- Diagonally (in all 4 diagonal directions)
- Backwards
- Overlapping with other instances

### Solution
The solution uses a comprehensive search algorithm that:
1. Checks every position in the grid as a potential starting point
2. Searches in all 8 possible directions from each position
3. Verifies if the word "XMAS" can be formed in each direction
4. Counts all valid occurrences, including overlapping ones

### Algorithm Details
- **Grid Size**: 140×140 characters
- **Search Directions**: 8 directions (horizontal, vertical, diagonal)
- **Time Complexity**: O(rows × cols × directions × word_length)
- **Space Complexity**: O(1) additional space

### Results
- **Answer**: 2520 occurrences of "XMAS"
- **Verification**: The example grid correctly shows 18 occurrences as expected

## Files
- `advent_of_code_2024_day4.py` - Main solution file
- `README.md` - This documentation

## Usage
```bash
python3 advent_of_code_2024_day4.py
```

## Author
Ryan Lee
