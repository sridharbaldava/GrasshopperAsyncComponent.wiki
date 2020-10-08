I think the following steps are required:

1. Override BeforeSolveInstance (which is called only once per solution) and cancel any running tasks. Then move your component into a state where it can begin queuing tasks.
1. Inside SolveInstance queue all the tasks you want to start off with, but probably do not start them quite yet. After you’re done queuing, set blank data to the outputs (or, if you’re willing to write extra code, assign the old data again).
1. Inside AfterSolveInstance or perhaps in response to the GH_Document.SolutionEnd event, begin running your tasks.
1. When all your tasks are complete and they haven’t been interrupted by a new solution (step 1), then trigger a new solution by calling this.ExpireSolution(true)*. Your component must be smart enough to distinguish between solutions where it’s supposed to cancel it’s tasks, and those where it’s supposed to harvest the finished data and assign it to outputs.

 \* do not call that method from a non-UI thread. If you’re not sure whether you’re on a UI thread or not, then you must either Invoke on the UI thread or call GH_Document.ScheduleSolution(), which is threadsafe.

[Discourse Thread](https://discourse.mcneel.com/t/c-understanding-computedata-and-solveinstance-what-happens-when/55613/3)
