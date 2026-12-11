# LeetCode in C++

[Implementation notes from the solutions](#implementation-notes-from-the-solutions) · [Compile one solution locally](#compile-one-solution-locally)

A source index for the collection. Each link opens the solution file directly.

### Arrays and search

[Two Sum](TwoSum/solution.cpp) · [Merge Sorted Array](MergeSortedArray/solution.cpp) · [Remove Duplicates from Sorted Array](RemoveDuplicatesfromSortedArray/solution.cpp) · [Remove Element](RemoveElement/solution.cpp) · [Search Insert Position](SearchInsertPosition/solution.cpp) · [Plus One](PlusOne/solution.cpp)

### Strings

[Find Index Of First Occurrence In String](FindIndexOfFirstOccurrenceInString/solution.cpp) · [Length of Last Word](LengthofLastWord/solution.cpp) · [Longest Common Prefix](LongestCommonPrefix/solution.cpp) · [Longest Palindrome](LongestPalindrome/solution.cpp) · [Reverse String](ReverseString/solution.cpp) · [String To Integer](StringToInteger/solution.cpp) · [Valid Palindrome](ValidPalindrome/solution.cpp) · [Roman To Integer](RomanToInteger/solution.cpp)

### Stacks

[Valid Parentheses](ValidParentheses/solution.cpp)

### Numbers and bits

[Add Binary](AddBinary/solution.cpp) · [Add Digits](AddDigits/solution.cpp) · [Happy Number](HappyNumber/solution.cpp) · [Number Palindrome](NumberPalindrome/solution.cpp) · [Numberof1Bits](Numberof1Bits/solution.cpp) · [Pow](Pow/solution.cpp) · [Single Number](SingleNumber/solution.cpp) · [Sqrt](Sqrt/solution.cpp)

Each folder is a separate exercise. To run one locally, supply a small driver with test inputs for its solution method.

## Implementation notes from the solutions

| Problem | Strategy in this repository | Cost characteristic |
| --- | --- | --- |
| [Two Sum](TwoSum/solution.cpp) | Store previously seen values and indices in `std::map`, then look up complements | Ordered-map operations give `O(n log n)` time |
| [Valid Parentheses](ValidParentheses/solution.cpp) | Push opening delimiters and match closers against the stack top | Linear scan and linear worst-case stack space |
| [Single Number](SingleNumber/solution.cpp) | Sort values, then compare adjacent pairs | Sorting dominates at `O(n log n)` |
| [Happy Number](HappyNumber/solution.cpp) | Repeated digit-square sums with a vector of previously seen sums | Linear search per cycle-detection step |
| [Merge Sorted Array](MergeSortedArray/solution.cpp) | Copy the second range into spare storage and call `std::inplace_merge` | Uses standard-library merge behavior |
| [Search Insert Position](SearchInsertPosition/solution.cpp) | `upper_bound` followed by a full `find` | The full search makes total time linear |

Complexities describe the checked-in strategy. For example, Single Number uses sorting rather than the XOR approach commonly associated with the problem, and Two Sum uses an ordered map.

## Compile one solution locally

The files define separate `Solution` classes. Some depend on headers and namespace imports normally provided by the platform. Give one solution its own driver rather than linking all of them into one executable.

~~~cpp
#include <map>
#include <vector>
#include <iostream>
using namespace std;
#include "TwoSum/solution.cpp"

int main()
{
    vector<int> values = {2, 7, 11, 15};
    vector<int> indices = Solution().twoSum(values, 9);
    for (int index : indices)
        cout << index << ' ';
    cout << '\n';
}
~~~

Save this as `main.cpp` at the repository root. Run `c++ -std=c++11 main.cpp -o two_sum` followed by `./two_sum`. It prints indices `0 1`. Each problem folder also includes its own prompt where available. There is no shared benchmark or automated suite, so passing one example demonstrates only that input.
