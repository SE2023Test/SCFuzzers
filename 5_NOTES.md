## Notes

Over Christmas, I used my free GPT quota to review my papers and drafts. GPT flagged an unusual pattern in Figure 5 in this paper, where ItyFuzz’s coverage gains looked roughly proportional to EF/CF’s.

The raw data are no longer available since four years have passed,  but I recovered an early version of the Python plotting script.

For each second, the script averaged each tool’s code coverage across datasets, weighting each dataset by the number of contracts tested by that tool.

After reviewing the script, I believe I have identified the source of the problem. I mistakenly used EF/CF’s accumulated coverage (`y_draw_efcf`) instead of ItyFuzz’s accumulated coverage (`y_draw_ityfuzz`) when updating the weighted sum for ItyFuzz. The following is an excerpt from the original plotting script.

```
y_cf_draw_ityfuzz = ....... # Process previous datasets for ItyFuzz

# Process another dataset for ItyFuzz
y_cf_draw_ityfuzz = readData("../datasetX/ityfuzz.txt")
number = ...  # Number of contracts tested

if int(number) > 0:
    totalNumber = totalNumber + int(number)
    y_cf_draw_ityfuzz = numpy.array(y_cf_draw_ityfuzz) * int(number)
    y_draw_ityfuzz = y_draw_efcf + y_cf_draw_ityfuzz

# Calculate the weighted average
y_draw_ityfuzz = y_draw_ityfuzz / totalNumber
```

This was likely a programming oversight, given the large number of tools and datasets I had to process. Consequently, the plotted ItyFuzz curve incorporated EF/CF’s accumulated coverage. As for why ItyFuzz’s remaining coverage contribution appeared constant, one explanation is an error in our instrumentation of ItyFuzz’s Rust code. ItyFuzz uses different mechanisms for collecting fuzzing feedback and measuring instruction coverage. I may have misunderstood these mechanisms, leading to errors in our instrumentation implementation. Alternatively, I may have made an error when aggregating the coverage data.

Separately, as I recall, the version of EF/CF used in our experiments had an initialization phase that lasted about one second. To account for this, I manually inserted a zero for the first second in the final array of averaged coverage values and removed the value at 1,800 seconds.

In my assessment, this error does not materially affect the survey’s overall conclusions or main findings. Its impact is limited to ItyFuzz’s coverage curve in Figure 5. ItyFuzz was excluded from the vulnerability detection due to a lack of built-in oracles, so this error **does not** affect our findings on the other four RQs or our conclusion that ConFuzzius performed best overall (p. 10). I apologize for the oversight and am considering a clarification on arXiv.
