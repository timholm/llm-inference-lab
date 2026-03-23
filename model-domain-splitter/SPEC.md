# model-domain-splitter

**Language:** python
**Source:** http://arxiv.org/abs/2603.19149v1
**Estimated lines:** 200

## Problem

Continued pretraining on specialized domains wastes compute because there's no principled way to allocate budget between general and specialized training.

## Solution

Build an optimizer that uses scaling laws to predict loss for a model of size N with D pretraining and D' specialization tokens, then finds the optimal compute split. Takes model size and domain as input, outputs an allocation schedule that maximizes domain performance per FLOP.

## Expected Files

["split_optimizer.py","scaling_laws.py","README.md","test_optimizer.py"]
