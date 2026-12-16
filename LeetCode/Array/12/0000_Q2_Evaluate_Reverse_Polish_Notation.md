# . Q2. Evaluate Reverse Polish Notation

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow) ![Language](https://img.shields.io/badge/Language-Unknown-blue) ![Runtime](https://img.shields.io/badge/Runtime-N%2FA-success) ![Memory](https://img.shields.io/badge/Memory-N%2FA-informational)

## Problem Info

| Property | Value |
| --- | --- |
| **Difficulty** | Medium |
| **Topics** | Array, Math, Stack |
| **Language** | Unknown |
| **Runtime** | N/A |
| **Memory** | N/A |
| **Submitted** | December 16, 2026 at 08:48 PM |
| **Link** | [View on LeetCode](https://leetcode.com/problems/evaluate-reverse-polish-notation/submissions/2218511340/) |

## Solution

```unknown

                int result = 0;
                if(tokens[i] == "+"){
                    result = b + a;
                }else if(tokens[i] == "-"){
                    result =  b - a;   
                }else if(tokens[i] == "*"){
                    result = a * b;
                }else{
                    result = b / a;
                }
                st.push(result);
            }else{
                st.push(stoi(tokens[i]));
            }
        }


```

---
*Auto-synced by LeetCode Git Sync on 2026-12-16*