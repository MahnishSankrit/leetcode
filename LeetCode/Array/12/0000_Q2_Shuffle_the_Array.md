# . Q2. Shuffle the Array

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | Array |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 15, 2026 at 12:09 AM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/shuffle-the-array/submissions/2217140344/) |

## Solution

```unknown
    vector<int> shuffle(vector<int>& nums, int n) {
        int m=nums.size();
        int i=0; 
        int j=n;
        
        vector<int> ans(m);

        for(int k=0; k<m; k = k+ 2){
            ans[k] = nums[i];
        }
public:
class Solution {

            ans[k+1] = nums[j];
            i++;
            j++;

```

---
*Auto-synced by LeetCode Git Sync on 2026-12-14*