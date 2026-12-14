# 1. Two Sum

![LeetCode](https://img.shields.io/badge/LeetCode-%25231-FFA116) ![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | Array, Hash Table |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 15, 2026 at 01:04 AM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/two-sum/) |

## Solution

```unknown
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        int n=nums.size();
        vector<int> ans(2, -1);
        bool flag = false;
        for(int i=0;i<n; i++){
            for(int j=i+1; j<n; j++){
                if(nums[i] + nums[j] == target){
                    ans[0] =i;
                    ans[1] = j;
                    flag = true;
                    break;
                }
            }
            if(flag) break;
        }


```

---
*Auto-synced by LeetCode Git Sync on 2026-12-14*