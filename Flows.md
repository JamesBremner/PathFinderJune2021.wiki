This option finds maximum flow through graph of links with specified maximum capacity

# Input

## format

The first line specifies the calculation required.  It must contain

`format flows`

## graph mode

| Column | Description |
|---|---|
1 | g for graph

If present, this must be the second line.  It specifies that the links are directed.  If absent the links are undirected.

## Links
| Column | Description |
|---|---|
1 | l for link
2 | src node name
3 | dst node name
4 | maximum capacity

## start
| Column | Description |
|---|---|
1 | s
2 | starting node name


## end
| Column | Description |
|---|---|
1 | e
2 | node name

## Example

```
format flows
l a b 300
l a c 200
l b d 500
l c d 500
s a
e d


total flow 500
```


