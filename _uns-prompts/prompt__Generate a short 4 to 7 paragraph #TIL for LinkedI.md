<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Generate a short 4 to 7 paragraph \#TIL for LinkedIn on this issue. Include emoji but don't overdo it

\#TIL 🧠

Today I learned that a Windows “You need permission to perform this action” error can be a red herring. In my case, the folder permissions were fine — the real problem was that the folder was still open in VS Code. 😅

That mismatch is a good reminder that error messages don’t always point to the actual cause. Sometimes Windows is reporting a generic access issue when the underlying problem is just a locked file or folder handle.

I spent time checking ownership, inheritance, and folder security settings because those were the obvious suspects. But the fix turned out to be much simpler: fully close the app that’s using the folder and try again.

The takeaway: when a repo or Documents folder suddenly acts “permission denied,” check for open editors, terminals, sync tools, or background processes first. On a coding machine, the app lock can be the real culprit more often than the ACLs. 🔒

Useful reminder for future me: before changing permissions, ask, “Is something still using this file?”

