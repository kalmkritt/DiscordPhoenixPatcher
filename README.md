# Discord-Phoenix
Hey! It's krit, the creator of this fixed version. I stumbled upon this and saw that Vendicated's version of the Phoenix patcher, unfortunately doesnt work, it always says "No Phoenix host function references 2026-11-phoenix-app-access or 2026-12-phoenix-app-access-desktop for x86_64.", the issue was that the old patcher still looks for 2026-11-phoenix-app-access / 2026-12-phoenix-app-access-desktop evaluator functions, those references are gone, so this was fixed, now, it finds account-grant lookup, finds the branch that guards the “granted” store, and NOPs that branch, so it works perfectly.

Any issues?

Let me know in Issues! ill fix it for you.

x64

Linux and Windows
