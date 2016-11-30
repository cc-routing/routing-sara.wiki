See https://github.com/blahami2/routing-tester

# Preprocessing
## Goals
- Minimize routing time inside a partition
- Minimize number of cut edges

## Settings
- Cell size: 1000; 50000; *2
- Cell ratio: 0.1; 1; +0.1
- Core ratio: 0.1; 1; +0.1
- Low interval probability: 0.01; 0.5; *2
- Low interval <0,?>: 0.1; 0.9; +0.1
- Number of assembly runs: 1; 1000; +50

### Default
- Cell size: 10000
- Cell ratio: 1
- Core ratio: 0.1
- Low interval probability: 0.03
- Low interval <0,?>: 0.6
- Number of assembly runs: 1000

## Result format
- CSV
- Table with columns
  - Input info (see above)
  - Number of cells
  - Minimum cell size
  - Maximum cell size
  - Median cell size
  - Average cell size
  - Number of cut edges
  - Filtering time
  - Assembly time

## Tips
- Perform query operation and measure performance on the actual output as one of the metrics
- Run query multiple times in order to get rid of side-effects (JIT, etc.)
    - Also makes sure some operations take enough time in order to force optimizations (for example insert empty loop cycles - they will be emitted via optimizations)
- Bigger cell size leads to fewer cut edges, which leads to better performance accross cells, but also to worse performance inside a cell, test both at the same time and find minimum!

# Query
- Test query time/performance

1. Generate dataset (see [generating dataset](https://github.com/blahami2/routing-tester/wiki/Generating-test-dataset))
1. Compare algorithms (see [compare algorithms](https://github.com/blahami2/routing-tester/wiki/Comparing-algorithms))