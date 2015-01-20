```
// x = 0, 1, 2, 3, 4
for x in 0..5:
  out(x)
end

// x = 0, 2, 4
for x in 0..5 by 2:
  out(x)
end

// for each loop
// for x in <iterable>:
// x = 0, 1, 2, 3, 4, 5
for x in [0, 1, 2, 3, 4, 5]:
  out(x)
end

// for each loop keeping track of count (see python's enumerate)
// for x in index(<iterable>):
// x = (0, 't'), (1, 'e'), (2, 'a')
// __Rachel: It seems like this would just give the index, not both the index and the element. A word like enumerate might be better__
for x in index(['t', 'e', 'a']):
  out(x)
end

// Do something a number of times without keeping track of indexes
// output: "teascript rules!\nteascript rules!\nteascript rules!\nteascript rules!\nteascript rules!\n"
// We could also think of other keywords to use instead of do to reduce confusion, like repeat
// __Rachel: I vote for a word like repeat to reduce confusion__
do 5*:
  out('teascript rules!')
end
```