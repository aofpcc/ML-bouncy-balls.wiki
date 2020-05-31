## In this page, I'll show how the model has been trained.

1. I will show I give score to a player.

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/base_screen_with_score.png"/>
</p>

```
You'll see the score on the left top. Every 7 frame, I gave 1 score. 
Yes! My game frame rate is fixed.
```

2. I use NEAT-Python to train my model.
I set population size to be about 20 - 50.

* Input node: 10

```
10 inputs are distance to top, left, right, bottom, distance to 3 closest obstacles axis.
To be simple, 2 inputs for distance of x and y for each obstacle to a player.
```

* Output node: 2

```
In this game, you can pick to jump to left or right.
So, node 1 for jump or not. 2 for left or right.
```

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/gen-1.png"/>
</p>

3. Each generation, the models are generated with some mechanism.
It uses Genetic algorithms to upgrade those models to be decent to solve
the problem.

![](https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/gen-1.png "gen-1") ![](https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/gen-1-more.png "gen-1-more") ![](https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/gen-1-last-long.png "gen-1-last-long")

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/gen-3.png "/>
</p>

4. Until I get best one. 

<p align="center">
  <img src="https://raw.githubusercontent.com/aofpcc/ML-bouncy-balls/master/documents/pattern-a-winner.png "/>
</p>

```
The image above, I didn't make it run until it dies because I try once and it's endless.
```