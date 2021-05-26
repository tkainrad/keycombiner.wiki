# Confidence Value

## Calculation

KeyCombiner uses all available practice run statistics to calculate the confidence value for a combination.The following metrics are considered:

- Number of times that the combination was typed correctly
- Number of times that the combination was skipped
- Number of times that the combination was typed with errors
- Average time it took to type the combinations


The formula is as follows:

<img src="https://render.githubusercontent.com/render/math?math=Confidence=\frac{num\_correct - num\_skipped - 2 * num\_error}{avg\_time}">

The average time is in seconds, but *not* rounded to Integers. If it is below 1 second, the confidence value increases accordingly.

## Mastered Combinations

KeyCombiner deems a combination as mastered when its confidence value is >= 3. If the confidence value of an already mastered combination falls below 3, it is no longer mastered.

## Advanced considerations

- **If a combination is typed with key hints, it does not count towards the confidence value. Similarly, it does not change the average time. This does not mean that you need to disable key hints to improve the confidence values. You only need to type the combinations before the key hints appear.**
- **If a practice run is deleted, so are its associated combination statistics. Therefore, the practice run will no longer affect any confidence values.**
