# Repair what if

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
A model of one type of machine that predicts how its readings change after each possible repair or recovery step.

## Has anyone done it?
Nearly. Closer than the first answer said: Edviro (YC Summer 2026) sells building software that it says builds a world model of a site, finds the fault and simulates maintenance fixes before anyone does them, and General Electric patented estimating a jet engine's health after each possible repair package, but I found nobody showing a model that compares repairs for an unclear fault and picks the right first one.

## What is still missing
A test on real repair records where the cause is unclear, showing that a model picks the right first repair more often than a table of past fixes. No public dataset of repairs with readings before and after was found. No buyer was found asking for this. ChargerHelp's report page does say 36% of outages need repeat site visits and cause 48% of downtime, but it sells the fix and also blames slow handoffs between vendors, which this model would not cure. Not checked: the full ChargerHelp report, whether General Electric uses its patent in a product, Awomo, and any customer proof of Edviro's simulated repairs.

## The simplest thing people would do instead
Success rates of past fixes for each fault code and model, automatic resets, and older probability-based troubleshooting that picks the cheapest next check or repair. That last method dates from a 1996 paper (https://arxiv.org/abs/1302.3563) and was developed for Scania trucks in a 2015 thesis. reev says pattern matching with a language model already brings back 30% of faulted or offline chargers.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
