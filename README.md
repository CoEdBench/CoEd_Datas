# CoEd Datas

Experimental data for the CoEd benchmark — code change propagation evaluation results.

## Structure

```
RQ1/                       # Main comparison results
  Agent.7z                 # Agent pipeline results (4 models)
  Pipeline(TooLarge_UsingZip).7z  # Pipeline results (7 models)
RQ2/                       # SFT data
  Qwen_SFT/
    Qwen_SFT.7z
    LLM_logs.7z
RQ3/                       # Qualitative analysis
  example_traces/          # Example trajectories per model
  rq3_analysis.md
  rq3_task_hash_mapping.json/.md
test_filtered.jsonl        # Test set (2,095 instances)
train.jsonl                # Training set (6,078 instances)
train_set.json             # Training set in SFT format
```