# LLM-LongMemory-EdgeCloud-Adapter
This project implements a large-scale user-oriented LLM long-term memory system based on edge-cloud collaborative lightweight Adapter architecture

# The core design：
- Freeze base LLM
- Per-user lightweight LoRA Adapter
- Local training on mobile phone
- Cloud-only weight synchronization
- Continuous user personality & long-term memory

# Core Features
- Reduce server-side compute cost by 90%+
- User personality is encoded in Adapter weights (<5MB/user)
- Privacy-first：raw conversation never leaves device
- Cross-device consistent personality
- Support high-end / mid-range / low-end mobile devices

# Architecture
Cloud Base LLM（Frozen）→ Mobile Quantized LLM + LoRA Adapter → Local Lightweight Training → Cloud Sync（incremental）→ Cross-device Restore

# Core Code Structure
```sh
long_memory_adapter/
  model/        # LoRA + model wrap
  edge/         # local train & sync
  cloud/        # user storage
  demo.py
```
