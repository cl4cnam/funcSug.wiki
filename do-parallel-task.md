General case
-----------
Just code:
```gdscript
parallel ||
	yourFirstTask
	...
||
	yourSecondTask
	...
||
	...
||
	yourLastTask
	...
```
> [!NOTE]
> This is called a "parallel construct". This construct terminates only when **all** your tasks are finished. So, following instructions are executed only then.

If you want to terminate the parallel construct earlier
---------------------------------

#### If you want to terminate the parallel construct as soon as the N<sup>th</sup> task is terminated
code:
```gdscript
parallel exitWith branch N ||
	yourFirstTask
	...
||
	yourSecondTask
	...
||
	...
||
	yourLastTask
	...
```
> [!NOTE]
> When the N<sup>th</sup> task is terminated, all the other tasks are discontinued.
#### If you want to terminate the parallel construct as soon as N tasks are terminated
code:
```gdscript
parallel exitAfter N finished ||
	yourFirstTask
	...
||
	yourSecondTask
	...
||
	...
||
	yourLastTask
	...
```
> [!NOTE]
> When N tasks are terminated, all the other tasks are discontinued.
