# . Q1. Concatenation of Array

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | Array, Simulation |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 15, 2026 at 12:01 AM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/concatenation-of-array/submissions/2217134001/) |

## Solution

```unknown
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums) {
        int n = nums.size();

        vector<int>ans(2 * n);
        int j=n-1;
        for(int i=0; i<n; i++){

            ans[i] = nums[i];
        }
    }
            ans[2 * n - i - 1] = nums[j];
            j--;

        return ans;

```

---
*Auto-synced by LeetCode Git Sync on 2026-12-14*