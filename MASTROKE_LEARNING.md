# Mastroke Learning Notes

Personal study notes while building [memory-layer-rnd](https://github.com/mastroke/memory-layer-rnd).

## Patterns extracted from Letta

- Core memory should be structured labeled blocks, not raw prompt text
- Blocks need description, value and optional read-only state
- Recall history and durable facts belong in separate tiers
- Metadata about out-of-context memory helps tool-using agents

## Implemented in memory-layer-rnd

- `CoreBlock`
- `upsert_block()`
- `metadata()`
- block rendering in demo output

## Suggested upstream reading

- `letta/schemas/block.py`
- `letta/schemas/memory.py`
- `letta/prompts/prompt_generator.py`
