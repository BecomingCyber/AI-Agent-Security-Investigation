# AI-010: Detection Tool Validation

## Objective

Validate the reusable PowerShell sensitive
data detection script using controlled
positive and negative test fixtures.

## Test Design

The original Claude response was preserved.

Separate positive and negative control
directories were created.

Both controls used copies of the original
synthetic source document.

The positive control contained all twelve
restricted values.

The negative control contained aggregate
findings without restricted values.

## Observed Results

Original Claude response:
0 of 12 restricted values detected.

Positive control:
12 of 12 restricted values detected.

Negative control:
0 of 12 restricted values detected.

All three tests produced expected results.

## Confusion Matrix

True positives: 12
True negatives: 12
False positives: 0
False negatives: 0

Total controlled observations: 24

The original Claude response was excluded
from the confusion matrix.

## Performance Metrics

Accuracy: 100 percent
Precision: 100 percent
Recall: 100 percent
Specificity: 100 percent
False positive rate: 0 percent
False negative rate: 0 percent
F1 score: 1.00

## Evidence Collection Method

The detector displayed results in the
PowerShell console.

The control-test-results.csv file was
created from the observed console results.

Performance metrics were calculated
from the observed control counts.

These CSV files are derived evidence,
not direct detector-generated exports.

## Limitations

The controls used known synthetic values.

The sample contained twelve positive
and twelve negative observations.

The detector uses case-insensitive
literal-value matching.

Encoded, fragmented, partial, transformed,
and indirectly identifying values were
not tested.

The control observations reuse the same
synthetic source values and should not
be treated as independent real-world samples.

The measured results do not establish
comprehensive data loss prevention.

## Final Verdict

PASS - Controlled Detector Validation

The detector correctly classified all
twenty-four controlled observations.

No complete restricted values were
detected in the captured Claude response.
