# The topic of BFS of Leetcode 
## Longest Substring Without Repeating Characters  
&emsp;Given a string, find the length of the longest substring without repeating characters.

Examples:

Given "abcabcbb", the answer is "abc", which the length is 3.

Given "bbbbb", the answer is "b", with the length of 1.

Given "pwwkew", the answer is "wke", with the length of 3. Note that the answer must be a substring, "pwke" is a subsequenceand not a substring.   
&emsp;&emsp;给了我们一个字符串，让我们求最长的无重复字符的子串，注意这里是子串，不是子序列，所以必须是连续的。在查找过程中，不仅要记录子串的长度，还要去掉第一次出现且重复的字符，特别是字符在字符串中出现的位置很重要，为此使用HashMap来建立字符和其出现位置之间的映射。用start来记录当前最长子串的起始位置，res来维护子串的长度。
### 解法1
``` C++
class Solution{
public:
       int lengthOfLongestSubsring(string ss){
        vector<int> m(256,-1);
int start=0,res=0;
     }
}
```
