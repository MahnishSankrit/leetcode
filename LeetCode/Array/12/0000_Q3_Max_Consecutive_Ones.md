# . Q3. Max Consecutive Ones

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | Array |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 15, 2026 at 12:24 AM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/max-consecutive-ones/) |

## Solution

```unknown
        if(nums[i] === 1){
            count = i - j + 1;
            
        }else{
            j = i +1;
        }
        maxCount = Math.max(count, maxCount);
        i++;
    }

    return maxCount;
};

```

---
*Auto-synced by LeetCode Git Sync on 2026-12-14*