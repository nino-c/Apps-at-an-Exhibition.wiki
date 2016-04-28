# Features to create #

## to improve auto-instance set finding ##
- [x] enforce only one instance per seed vector
  - [x] index by json? [ended up using FK in postgres]
- [x] one snapshot per vector-instance (for non-animated)
- [x] vary one param
- vary multiple params
- vary color type

## Math-related ##
- [x] build set of base functions that are avail by default
  - [x] cartesian product
  - [x] draw axes
  - [x] draw func in 1 var
    - maybe each user should be able to save snippets and share, like Cart. prod. function

## Design ##

- instead of 4-9-16-etc grid, show groups of snapshots as:
  - Sierpenski triangle containing snapshots, with inf. zoom
    - (Sierpenski carpet probably better)
    - only for featured app perhaps