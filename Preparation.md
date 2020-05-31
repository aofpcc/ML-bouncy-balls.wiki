## In this page, I'll show some problems and what I have done a bit.

* First, this is the main screen. I made it not too white, so I added some grid.

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/base_screen.png"/>
</p>

* Second, I cannot make it work by rectangular obstacles and circular player. Then
I change the obstacles to be circular. So, it's easier.

* Third, I have encountered some problems that random position of generate obstacle
are not good. I cannot train the model by non fixed pattern, so I fixed 5 lines that
the obstacle can be generated. 
```
Note!! Red lines are shown below only for display how the obstacles will be 
```

```
The lines below I will call those 1 2 3 4 and 5 respectively from left to right.
```

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/5-base-line.png"/>
</p>

* Even I added 5 lines for limit how the obstacles go, sometimes obstacles always go 
1 1 1 1 or 2 2 2 2. Then the model cannot be trained efficiently. 

* I decided to add 3 patterns to train them.

```
1. Patten A: 1 2 3 4 5 and so on.
```

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/pattern-a.png"/>
</p>

```
2. Patten B: 5 4 3 2 1 and so on.
```

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/pattern-b.png"/>
</p>

```
3. Patten C: 2 4 2 4 3 and so on.
```

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/pattern-c.png"/>
</p>

