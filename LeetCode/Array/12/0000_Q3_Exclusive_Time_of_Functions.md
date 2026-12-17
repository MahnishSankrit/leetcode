# . Q3. Exclusive Time of Functions

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Medium |
| **Topics** | Array, Stack |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 18, 2026 at 12:03 AM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/exclusive-time-of-functions/submissions/2219382831/) |

## Solution

```unknown

            int time = stoi(s.substr(pos2 + 1));

            if(status == "start"){
                if(!st.empty()){
                    ans[st.top()] += time  - prev;

                }

                st.push(id);
                prev = time;
            }else{
                ans[st.top()]   += time - prev + 1;
                st.pop();
                prev = time + 1;
            }
        }

```

---
*Auto-synced by LeetCode Git Sync on 2026-12-17*