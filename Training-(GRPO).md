# Training with GRPO

Qwen2.5-3B + Unsloth 4-bit, LoRA r=16, 200 steps, group size 8.
Curriculum: startup (40%) -> optimization (35%) -> disturbance (25%).
Result: +42% profit vs PID, 0 shutdowns.
