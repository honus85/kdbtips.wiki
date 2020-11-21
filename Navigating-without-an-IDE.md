
## List tables, functions, and variables

### List tables
```\a``` or ```system "a"```

### List functions
```\f``` or system ```"f"```

### List variables
```\v``` or system ```"v"```

### Listing all tables, functions and variables in process

```raze value {:x!{![sv[`;] each x cross `Tables`Functions`Variables; system each "afv" cross enlist[" "] cross enlist string x]} each x} [{raze x,.z.s'[{x where{@[{1#get x};x;`]~1#.q}'[x]}` sv'x,'key x]}`]```