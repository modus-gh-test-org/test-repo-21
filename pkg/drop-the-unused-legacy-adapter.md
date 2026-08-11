# Drop the unused legacy adapter

Requests could previously hang forever when the upstream stopped responding. This adds an explicit timeout and surfaces it as a typed error.

Change #5 of 5 on branch `pr/20260811-105826-5-drop-the-unused-legacy-adapter`.
