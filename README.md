Word Break II - Java Solution
An efficient implementation of the Word Break II problem using Backtracking with Memoization in Java.
Problem Description
Given a string s and a dictionary of strings wordDict, add spaces in s to construct a sentence where each word is a valid dictionary word. Return all such possible sentences in any order. The same word in the dictionary may be reused multiple times.
Solution Approach
The solution employs a Top-Down Dynamic Programming (Backtracking + Memoization) strategy:
Memoization Map: A HashMap stores already computed results for specific substrings to avoid redundant recursive calls and improve performance.
Recursive DFS: The algorithm iterates through the dictionary to check if the current string starts with a valid word.
Path Construction: If a prefix matches, the function recursively processes the remainder of the string, appending the results to form complete sentences.
Base Case: When a word matches the entire remaining string exactly, it marks the end of a valid sentence path.
Complexity
Time Complexity: 
                in the worst case (due to the number of possible sentences), but heavily optimized by the memoization table.
Space Complexity: 
                to store the memoized results and the generated sentences.
