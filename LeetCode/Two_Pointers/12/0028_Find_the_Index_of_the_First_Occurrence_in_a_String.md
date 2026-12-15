# 28. Find the Index of the First Occurrence in a String

![LeetCode](https://img.shields.io/badge/LeetCode-%252328-FFA116) ![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Easy |
| **Topics** | Two Pointers, String, String Matching, Z Algorithm, Knuth–Morris–Pratt Algorithm, Boyer–Moore String-Search Algorithm |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 16, 2026 at 02:37 AM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/submissions/2217971204/) |

## Solution

```unknown

            for(j = 0; j < m; j++) {
                if(haystack[i + j] != needle[j]) {
                    break;
                }
            }

            if(j == m) {
                return i;
            }
        }

        return -1;
    }
};

```

---
*Auto-synced by LeetCode Git Sync on 2026-12-15*