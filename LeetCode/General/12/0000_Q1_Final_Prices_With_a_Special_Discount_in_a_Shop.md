# . Q1. Final Prices With a Special Discount in a Shop

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | General |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 18, 2026 at 11:40 PM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/submissions/2220026661/) |

## Solution

```unknown
        for(int i = 0; i < n; i++) {

            for(int j = i + 1; j < n; j++) {

                if(prices[j] <= prices[i]) {
                    ans[i] = prices[i] - prices
                    [j];
                    break;
                }
            }
        }

        return ans;
    }
};

```

---
*Auto-synced by LeetCode Git Sync on 2026-12-18*