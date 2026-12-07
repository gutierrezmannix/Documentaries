# Timelines with the Nationscape file — what failed and what build .125 changed

This note uses the Nationscape survey file (Democracy Fund + UCLA, July 2019 – February 2021; 7,418 rows × 739
variables as loaded). It covers what went wrong when the file was charted on **Charts → Timelines**, what the
calculator does now (build 2026-12-07.125), and what to watch for when charting it. Only aggregate charts are shown
here. The raw data file is not in this repository.

## 1. The problem: the date was text

![Before: typing "wave" or "start" under Over (time) found nothing](0-before-over-time.png)

Nationscape stores the interview date as **text**, not as a number:

| Variable | Example value | What it is |
| --- | --- | --- |
| `start_date` | `2020-11-13 07:34:27` | when the respondent started, in UTC |
| `ns_source_wave` | `ns20200402`, `ns20200402_parallel` | the weekly wave the interview belongs to (80 waves) |
| `ns_source_file` | `ns20200402.dta` | the file it came from |

Over (time) used to list **number variables only**, so none of these could be chosen. Even read as numbers, a point
for every day would have been noise: about 13 interviews a day.

## 2. What the Timeline does now

![The controls: Over (time) = start_date, Time step, From / To as dates](1-controls.png)

- **Over (time) lists date variables.** These are text dates in the usual forms (2020-03-02, 3/2/2020, Mar 2 2020,
  2020m3, 2020q1), wave folders such as `ns20200402_parallel`, numbers written 20200402, and Stata dates.
- **Time step:** Day · Week · Month · Quarter · Year. A week runs Monday to Sunday. The calculator picks the finest
  step that gives about 100 or more people a point. For this file that is the month.
- **The axis shows the calendar** (Jul 2019, Oct 2019, Jan 2020 …). Tooltips name the week ("week of 13 Jul 2020"),
  and the data table writes 2020-07-13.
- **From / To take dates:** 2020-03-01, 2020-03, 2020q1 or 2020.

### The default: % giving each answer, by month

![trump_biden by month](2-trump-biden-by-month.png)

### By week, "Don't know" left out, 3-week average and 95% interval

![trump_biden by week, smoothed, with intervals](3-trump-biden-by-week-smoothed.png)

The dots are single weeks. The line pools each week with the one before and the one after (a pooled estimate, not
an average of the three weekly figures). The band is the 95% interval, using `weight` as a sampling weight (as
Stata's `mean [pw=weight]`). With about 70–90 respondents a week, one week moves 10 points by chance, so the smoothed
line is the one to read.

### By the survey's own waves (`ns_source_wave`, Time step → Day)

![trump_biden by wave](4-trump-biden-by-wave.png)

Each point is one weekly wave. Parallel samples (`_parallel`, 6% of rows) fall on the date of their wave.

### A question asked over the whole period

![right_track by month](5-right-track-by-month.png)

"Off on the wrong track" rises from about 50% at the start of 2020 to over 70% in June 2020. The last point (Feb
2021) rests on 25 interviews, and the chart's note says so.

## 3. Issues in the data to keep in mind

1. **"Not Asked" is coded 888 in 175 variables.** A question that a wave did not ask is stored as 888 = Not Asked,
   not as missing. Before this build, "% giving each answer" counted it as an answer: a question asked in half the
   waves showed a 50% "Not Asked" line, and every other answer was halved. Not Asked is now left out by default
   (the subtitle says "left out: Not Asked"). **Leave out → nothing** puts it back.

   ![not_trump with Not Asked left out](6-not-trump-not-asked-left-out.png)

2. **"Don't know" / "Not sure" are coded 999 in 405 variables.** They are counted by default because they are
   answers, shown in grey. One click under **Leave out** removes them, and then the 100% is "those who chose a
   side". Say which base you use. Over the whole period, Biden's weighted share is 49.8% of everyone but 57.6% of those
   who chose a side, because 13.5% said Don't Know.
3. **Questions change over time.** `trump_biden` stops after the 10 Sep 2020 wave, and `not_trump` stops in Nov 2020.
   The chart's note now gives the dates ("trump_biden has values only from Jul 2019 to Sep 2020, while start_date runs
   to Feb 2021"), so the later rows are not silently missing.
4. **Thin months at the edges.** July 2019 (210 interviews) and February 2021 (25) are partial months. The note names
   any point with fewer than 30 people.
5. **Dates are in UTC.** An evening interview in the U.S. is dated the next day. This matters for daily charts, not
   weekly or monthly ones. Use `ns_source_wave` to work by the survey's own waves.
6. **Weights.** `weight` adjusts each wave toward the U.S. adult population on demographics. Every chart above is weighted ("weighted by
   weight" at the bottom). Unweighted figures overrepresent the kinds of people who answer online panels.
7. **Labels are cut at 80 characters by Stata** ("…in the 202..."). The title now wraps. Write a full title under
   Customize for a report.

## 4. Doing the same in Stata or R

**› Print in console** under the chart now writes code that reads the date first and counts it by the same step:

```stata
preserve
generate double _day = date(substr(start_date, 1, 10), "YMD")
format _day %td
generate double _time = _day - mod(dow(_day) + 6, 7)   // the Monday of the week
format _time %td
tabulate trump_biden if !inlist(trump_biden, 999), generate(_a)   // left out: 999
collapse (mean) _a* [pw=weight], by(_time)
...
restore
```

```r
day <- as.Date(substr(df$start_date, 1, 10))
df$time <- day - (as.integer(format(day, "%u")) - 1)   # the Monday of the week
```

The R lines take an unweighted mean. Use `survey::svyby()` with the weight to match the chart.

Tests: `calculator/tests/timeline-dates.test.mjs` in the website repository checks the weekly, monthly and quarterly
figures against a plain calendar calculation on synthetic data. It also runs the R code and compares it with the page.
