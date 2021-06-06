This option finds a set of nodes that cover every link.

# Input

A space delimited text file.

## Format

The first line must be

`format cams`

## Links

| Column | Description |
|---|---|
1 | 'l' for link
2 | src node name
3 | dst node name

# Example

```
format cams
l 0 1
l 0 2
l 1 2
l 1 3
l 2 4
l 3 4
l 3 5
```

![cams](https://user-images.githubusercontent.com/2046227/120936885-4fdc3800-c6d8-11eb-966a-577e1c81b1dd.png)

