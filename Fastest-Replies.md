# Getting the Fastest Replies from the Built-in AI

The first suggestion after starting Daybook can take longer while the model loads. Later ones are much quicker. These settings speed up both.

## Choose a smaller model

**Settings → Built-in private AI → Qwen3 4B** — about **twice as fast** as Qwen3 8B at a slight quality cost. If your computer is slow with the larger model, Daybook will suggest switching to 4B.

## Keep the model warm

**Settings → Built-in private AI → Free memory** — set to **After 30 minutes** so the model stays loaded between replies.

## Give it more CPU

**Settings → Built-in private AI → Processor use** — set to **Full speed while you work on email**. Lower this later if other apps feel sluggish.

## Shorter replies finish faster

In the reply window, choose **Short** for **Length**.

## Use a GPU if you have one

A graphics card with Vulkan support is picked up automatically and is **much** faster than CPU-only.

## Why the first suggestion is slow

Daybook keeps memory free by default. On the first **Suggest reply**, Daybook loads the model into memory, which can take several seconds. Pointing at **Suggest reply** without clicking also warms the model up.

Later suggestions reuse the loaded model and are much quicker — often under a second with Qwen3 4B on a GPU.

See [Built-in Private AI](Built-in-Private-AI) for the full setup.
