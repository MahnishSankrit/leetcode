# 4125. Find the Mirror Exception

![LeetCode](https://img.shields.io/badge/LeetCode-%25234125-FFA116) ![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | General |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | November 29, 2026 at 06:16 PM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/find-the-mirror-exception/) |

## Solution

```unknown
class Solution {
public:
    int digit(int n){
        int val  = 0;
        while(n != 0){
            int num = n % 10;
            val = val * 10 + num;
            n = n/10;
        }

        return val;
    }

    int findMirrorException(vector<int>& nums) {
        int n= nums.size();
        unordered_map<int, int> mp;

```

---
*Auto-synced by LeetCode Git Sync on 2026-11-29*