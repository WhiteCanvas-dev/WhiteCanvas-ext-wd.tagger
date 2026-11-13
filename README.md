**English** | [日本語](README.ja.md)

# WD Tagger v3

Runs SmilingWolf's WD v3 taggers (AI models that output Danbooru-style tags) on your own PC, and gives AI Tagger its tag suggestions. It needs AI Tagger to be useful.

## What it does

- Works out tags and a rating for an image, for AI Tagger to show as suggestions
- Runs on the CPU, so no GPU is needed. Images are not sent anywhere
- Lets you choose from four models

| Model | Download size | Notes |
|---|---|---|
| WD ViT v3 | about 379 MB | Light. The default |
| WD ConvNeXt v3 | about 395 MB | Middle |
| WD SwinV2 v3 | about 467 MB | Middle |
| WD EVA02-Large v3 | about 1.26 GB | Most accurate. Slow on a CPU |

## How to use

1. Install AI Tagger and this extension, and enable both.
2. Right-click an image and choose "Suggest tags with AI..." in AI Tagger.
3. The first time, the model starts to download and the run ends with an error. Progress and completion appear in the notification center. When the download is done, run it again.

To download ahead of time, choose the model under Settings → Extension → WD Tagger v3. With automatic download on, choosing a model that isn't downloaded yet starts the download right away.

## Settings

Change these under Settings → Extension → WD Tagger v3.

| Setting | What it controls | Default |
|---|---|---|
| Model | Which model to use. The list shows whether each one is downloaded | WD ViT v3 |
| Download the model and ONNX Runtime automatically on first use | Downloads the model and ONNX Runtime when first needed. When off, using a model that isn't downloaded is an error | On |
| Inference threads (0 for auto) | How many CPU threads to use. 0 decides automatically | 0 |

"About the models" at the top of the settings explains the models.

## Good to know

- This extension includes an executable (`bin/windows/plugin.exe`) that does the work. It runs on Windows only.
- On first use it downloads, besides the model, ONNX Runtime (about 80 MB) from Microsoft's GitHub releases. Models come from Hugging Face.
- Downloads are saved in `ext-data/wd.tagger/` in your profile. They stay when the extension is updated or uninstalled; delete the folder to free the space.
- One image takes from a few hundred milliseconds to a few seconds. Loading a model the first time takes longer.
- The models are released by SmilingWolf under the Apache-2.0 license.

## Source

The JavaScript side is `plugins/main.js`; the part that runs the model is in `native/src/main.rs`.
