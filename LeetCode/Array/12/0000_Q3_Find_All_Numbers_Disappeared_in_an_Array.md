# . Q3. Find All Numbers Disappeared in an Array

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | Array, Hash Table |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 15, 2026 at 12:53 AM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/submissions/2217161098/) |

## Solution

```unknown
        mp.set(nums[i], (mp.get(nums[i]) || 0) + 1)
    }

    for(let i=1; i<=n; i++){
        if(!mp.has(i)){
            arr.push(i);
        }
    }

   
        return arr;
};

```

---
*Auto-synced by LeetCode Git Sync on 2026-12-14*