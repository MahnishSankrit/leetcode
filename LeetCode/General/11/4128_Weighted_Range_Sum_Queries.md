# 4128. Weighted Range Sum Queries

![LeetCode](https://img.shields.io/badge/LeetCode-%25234128-FFA116) ![Difficulty](https://img.shields.io/badge/Difficulty-Hard-red) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Hard |
| **Topics** | General |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | November 29, 2026 at 06:49 PM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/weighted-range-sum-queries/submissions/2205813532/) |

## Solution

```unknown
        for(int i=0; i<m; i++){
            if(queries[i][0] == 1){
                nums[queries[i][1]] = queries[i][2];
            }else{
                int l = queries[i][1];
                int r = queries[i][2];

                long long val = solve(nums,l, r);
                ans.push_back(val);
            }
        }

        return ans;
    }
};
        vector<long long> ans;
        int m = queries.size();

```

---
*Auto-synced by LeetCode Git Sync on 2026-11-29*