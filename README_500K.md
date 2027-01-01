# 500,000-line generated regression suite

This archive includes the runnable MAI Mixed Reality Story Studio prototype plus **500,000 generated Python assertion lines**, partitioned into 20 source files. These are automatically generated validation scenarios, **not 500,000 lines of independently designed platform functionality**. The application remains a local prototype, not a complete licensed MAI/Graph/Quest integration.

Run platform: `python server/app.py`
Run a subset of generated tests from project root: `python -m pytest tests/generated/test_prompt_matrix_01.py` (pytest optional). Assertions can also be executed by importing a module and calling `test_generated_matrix()`.

The platform has no real MAI image generation, Microsoft Graph or Viva Engage authorization, or native XR runtime. HoloLens is documentation-only.
