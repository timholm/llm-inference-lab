# reasoning-xray

**Language:** python
**Source:** http://arxiv.org/abs/2603.19138v1
**Estimated lines:** 270

## Problem

Multi-pass LLM reasoning produces implicit control-flow patterns (pruning, lock-in, backtracking) that are invisible but critical for understanding agent behavior.

## Solution

Build a trace analyzer that instruments LLM reasoning traces, identifies four dominant implicit patterns (early pruning, path-dependent lock-in, targeted backtracking, knowledge-guided prioritization), and visualizes them as structured control-flow diagrams.

## Expected Files

["reasoning_xray.py","patterns.py","README.md","test_reasoning_xray.py"]
