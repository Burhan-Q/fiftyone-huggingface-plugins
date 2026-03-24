# Hugging Face Plugins for FiftyOne 🤗 ➕ <img src="https://gist.githubusercontent.com/jacobmarks/eb18cc90596f7310e4dad1be2526c070/raw/e05e51be697a9501f64fe8d1b7008fc5ebe56369/fiftyone_icon.svg" style="vertical-align: -5px;" width="30" height="30" alt="fiftyone icon">

<div align="center">

[![Discord](https://img.shields.io/badge/Discord-7289DA?logo=discord&logoColor=white)](https://discord.gg/fiftyone-community)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-purple?style=flat&logo=huggingface)](https://huggingface.co/Voxel51)
[![Voxel51 Blog](https://img.shields.io/badge/Voxel51_Blog-ff6d04?style=flat)](https://voxel51.com/blog)
[![Newsletter](https://img.shields.io/badge/Newsletter-BE5B25?logo=mail.ru&logoColor=white)](https://share.hsforms.com/1zpJ60ggaQtOoVeBqIZdaaA2ykyk)
[![LinkedIn](https://img.shields.io/badge/In-white?style=flat&label=Linked&labelColor=blue)](https://www.linkedin.com/company/voxel51)
[![Twitter](https://img.shields.io/badge/Twitter-000000?logo=x&logoColor=white)](https://x.com/voxel51)
[![Medium](https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white)](https://medium.com/voxel51)

</div>

This repository contains a collection of plugins for the [FiftyOne](https://fiftyone.ai/), which make it easier than ever to connect your models to your data.

In particular, the plugins in this repository make the functionality from the FiftyOne SDK's [Hugging Face integration](https://docs.voxel51.com/integrations/huggingface.html) available directly within the FiftyOne App.

The plugins in this repository are:

- [`@voxel51/huggingface_hub`](./plugins/huggingface_hub): A plugin that allows you to push FiftyOne datasets to the Hugging Face Hub, and load datasets from the Hub into FiftyOne.
- [`@voxel51/transformers`](./plugins/transformers): A plugin that allows you to run inference on your datasets using Hugging Face Transformers models.

## Installation

First, install the latest version of FiftyOne and Hugging Face libraries:

```bash
pip install -U fiftyone transformers huggingface_hub
```

Then, download the plugins:

```bash
fiftyone plugins download https://github.com/voxel51/fiftyone-huggingface-plugins
```

To install just one of the plugins, you can specify the plugin name. For example, to install the `@voxel51/transformers` plugin:

```bash
fiftyone plugins download https://github.com/voxel51/fiftyone-huggingface-plugins --plugin-names @voxel51/transfomers
```
