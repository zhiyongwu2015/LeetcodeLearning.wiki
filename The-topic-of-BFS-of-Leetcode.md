# The Solution of this topic
## 3.Longest Substring Without Repeating Characters  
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
        for(int i=0;i<ss.size();i++)
        {
          if(m[ss[i]]==-1||m[ss[i]]<start) 
                res=max(res,i-start+1);
           else
                start=m[ss[i]];
         m[ss[i]]=i+1; 
        }
        return res;
     }
}
```
### 解法2
``` C++
class Solution{
public:
       int lengthOfLongestSubsring(string ss){
        vector<int> m(256,-1);
        int start=0,res=0;
        for(int i=0;i<ss.size();i++)
        {
          start=max(start,m[ss[i]]);
          m[ss[i]]=i;
          res=max(res,i-left);
        }
        return res;
     }
}
```
### 解法3
&emsp;&emsp;使用set，把出现过的字符都放入set中，遇到set中没有的字符就加入set中并更新结果res，遇到重复的，从左边开始删字符，直到删到重复的字符停止：
``` C++
class Solution{
public:
       int lengthOfLongestSubsring(string ss){
        int res = 0, left = 0, i = 0, n = s.size();
        unordered_set<char> t;
        while (i < n) {
            if (!t.count(s[i])) {
                t.insert(s[i++]);
                res = max(res, (int)t.size());
            }  else {
                t.erase(s[left++]);
            }
        }
        return res;
     }
}
```    
    

## 5. Longest Palindromic Substring
Example 1:

Input: "babad"
Output: "bab"
Note: "aba" is also a valid answer.    

Example 2:

Input: "cbbd"
Output: "bb"    
&emsp;&emsp;