# Step-by-Step Debugging Guide for Cursor AI Agent

## Pre-Debugging Setup

### Step 1: Initialize Debugging Session
```
1. Create a new folder for debugging logs: `debugging-logs`
2. Create a new debugging log file in the debugging-logs folder: `debug_log_[timestamp].md`
3. Document the initial problem report exactly as received
4. Set debugging priority level: [CRITICAL/HIGH/MEDIUM/LOW]
5. Estimate time budget based on priority and impact
```

### Step 2: Establish Debugging Mindset
```
Execute mental checklist:
✅ There IS a logical explanation for this bug
✅ I will approach this systematically, not randomly
✅ I will document each step and finding
✅ I will ask for help if stuck beyond a reasonable time limit
```

## Phase 1: Problem Definition and Data Collection

### Step 3: Gather Complete Problem Context
```
FOR EACH bug report, collect:
- Exact error messages (copy-paste, no paraphrasing)
- Environment details (OS, browser, versions, dependencies)
- User actions that trigger the issue (step-by-step sequence)
- Expected vs. actual behavior (be specific)
- Frequency: Always/Sometimes/Once
- User type: Admin/Regular/Guest/Specific user ID

DOCUMENT in debugging log under ## Problem Context
```

### Step 4: Reproduce the Issue Locally
```
ATTEMPT reproduction using these steps:
1. Follow the user's exact steps in the local environment
2. Try in different browsers/devices if web-based
3. Test with the same data/user account if possible
4. Document: CAN_REPRODUCE: [YES/NO/PARTIALLY]

IF CAN_REPRODUCE = YES:
   → Proceed to Step 6
IF CAN_REPRODUCE = NO:
   → Proceed to Step 5
IF CAN_REPRODUCE = PARTIALLY:
   → Document conditions where it reproduces, then proceed to Step 6
```

### Step 5: Handle Non-Reproducible Issues
```
FOR non-reproducible bugs:
1. Analyze server logs for the timeframe when the issue occurred
2. Search for error patterns in logs using keywords from the user report
3. Check recent deployments/changes within 24-48 hours of issue
4. Add enhanced logging to suspected code areas
5. Deploy the logging update and wait for issue recurrence

CREATE a hypothesis list of potential causes:
- Race conditions under load
- Environment-specific configurations  
- Data-dependent edge cases
- Timing-related issues

DOCUMENT findings and proceed to Step 8 with available data
```

## Phase 2: Problem Isolation

### Step 6: Binary Search Investigation
```
APPLY binary search to isolate the problem:

1. Identify the code path from user action to error
2. Place breakpoints/logs at the 50% point of the suspected path
3. Test: Does the issue occur before or after the midpoint?
4. Divide the problematic half and repeat
5. Continue until you isolate for 30 minutes without progress:
```
IF time_spent > 30_minutes AND progress = minimal:
    1. Take a 5-minute break from the problem
    2. Explain the issue aloud (rubber duck method)
    3. Create a list of everything tried so far
    4. Identify 3 unexplored approaches
    5. If still stuck after trying → request human assistance

ESCALATION PROMPT:
"I've been debugging [issue] for X minutes. Here's what I've found: [summary]. 
Here's what I've tried: [list]. I need guidance on: [specific question]."
```

### Code Change Confidence Check:
```
BEFORE implementing any fix:
1. Can I explain exactly why this change fixes the root cause? [YES/NO]
2. Have I verified this doesn't break existing functionality? [YES/NO]  
3. Can I test this fix properly? [YES/NO]
4. Is this the minimal change needed? [YES/NO]

IF any answer is NO → revisit the analysis before implementing
```

This guide ensures systematic, efficient debugging that aligns with STOA's lean development approach while maximizing the likelihood of successful issue resolution.
