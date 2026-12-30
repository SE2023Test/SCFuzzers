## Notes

Over Christmas, I used my free GPT quota to review my papers and drafts. GPT flagged an unusual pattern in Figure 5 in this paper, where ItyFuzz’s coverage gains looked roughly proportional to EF/CF’s.

The raw data are no longer available since four years have passed,  but I recovered an early version of the Python plotting script from my email.

For each second, the script averaged each tool’s code coverage across datasets, weighting each dataset by the number of contracts tested by that tool.

For some datasets, I probably used the correct contract count as the weight but mistakenly referenced EF/CF’s coverage (`y_cf_efcf`) instead of ItyFuzz’s (`y_cf_ityfuzz`) when calculating ItyFuzz’s average. This may have resulted from a copy-and-paste error or a typo, given the many similar variable names in the script. 

This could partly explain why ItyFuzz’s coverage gains appeared proportional to EF/CF’s. As for the apparent lack of growth on datasets where ItyFuzz’s coverage was correctly referenced(`y_cf_ityfuzz`，Note that the script reused the same variable, `y_cf_ityfuzz`, to store ItyFuzz’s coverage data for each dataset.) , I see two possible explanations. First, ItyFuzz may have reached nearly its final coverage within the first few seconds, as I observed in follow-up experiments on several benchmarks. Figure 6 of《Towards Smart Contract Fuzzing on GPUs》 also shows that ItyFuzz’s coverage grew quickly at first and then changed very little. Second, there may have been an issue with how we processed ItyFuzz’s coverage data, causing us to capture little or none of its subsequent growth.

Separately, as I recall, the version of EF/CF used in our experiments had an initialization phase that lasted about one second. To account for this, I manually inserted a zero for the first second in the final array of averaged coverage values and removed the value at 1,800 seconds.

In my assessment, this error does not materially affect the survey’s overall conclusions or main findings. Its impact is limited to ItyFuzz’s coverage curve in Figure 5. ItyFuzz was excluded from the vulnerability detection due to a lack of built-in oracles, so this error **does not** affect our findings on the other four RQs or our conclusion that ConFuzzius performed best overall (p. 10). I apologize for the oversight and am considering a clarification on arXiv.
