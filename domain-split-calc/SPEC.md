# domain-split-calc

**Language:** python
**Source:** http://arxiv.org/abs/2603.19149v1
**Estimated lines:** 200

## Problem

Training domain-specialized models requires choosing compute allocation between pretraining and continued pretraining, but no tool predicts the optimal split.

## Solution

Build a compute allocation optimizer that uses scaling laws to predict loss for model size N with D pretraining and D' specialization tokens, recommending the optimal split across domains for any compute budget.

## Expected Files

["domain_split.py","scaling_laws.py","README.md","test_domain_split.py"]
