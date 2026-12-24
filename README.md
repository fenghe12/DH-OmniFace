<div align="center">

<img src="https://raw.githubusercontent.com/luna-ai-lab/DH-FaceVid-1K/main/assets/logo.svg" alt="DH-FaceVid-1K Logo" width="150">


# DH-OmniFace: A Large-Scale and Multi-Attribute Dataset Suite for Controllable Face Video Generation

<span style="font-size: 24px; font-weight: bold;">🎉 Accepted by IEEE Transactions on Multimedia (TMM), 2026 🎉</span>

[![Paper](https://img.shields.io/badge/IEEE%20TMM-2026%20Accepted-28a745)](#)
[![Project Website](https://img.shields.io/badge/DH--OmniFace-Website-4CAF50?logo=googlechrome&logoColor=white)](https://fenghe12.github.io/DH-OmniFace/)
[![Dataset on Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-DH--OmniFace-yellow?style=flat)](https://huggingface.co/datasets/jjuik2014/DH-OmniFace)

</div>

Official repository of **DH-OmniFace: A Large-Scale and Multi-Attribute Dataset Suite for Controllable Face Video Generation** (Accepted by **IEEE TMM 2026**).

*[He Feng](https://github.com/fenghe12), [Donglin Di](https://scholar.google.com/citations?hl=zh-CN&user=L8tcNioAAAAJ), [Tonghua Su](https://scholar.google.hk/citations?hl=zh-CN&user=67fxVzoAAAAJ), [Xiu Su](#), [Zhongjie Wang](#), [Xiangqian Wu](#), and [Lei Fan](https://hellodfan.github.io/)*

> 📢 **Release Notice:** The **DH-OmniFace** dataset suite will be publicly available soon on [Hugging Face](https://huggingface.co/datasets/jjuik2014/DH-OmniFace)—stay tuned! To access the dataset upon release, please submit an institutional access request on Hugging Face and agree to the `dh-facevid-1k` non-commercial research license.

---

## 📖 Dataset Overview

![Dataset Overview](static/images/figure1-0918.png)

Overview of the proposed DH-OmniFace. The suite includes seven components: DH-FaceVid-1K for talking face generation, DH-SingleVid for
complex body movements, DH-ReliFaceVid for diverse lighting conditions, DH-MVHeadVid for multi-view head poses, DH-EmoFaceVid for expressive
emotions, DH-LolFaceVid for authentic laughter, and DH-DrasFaceVid for large-angle head movements. The lower panels summarize our experiments:
i) fine-tuning generative backbones, ii) proposing the FACET benchmark, and iii) exploring joint training of face and full-body data to enhance quality and diversity in full-body video generation.

---

## 📥 Download

![Application](static\images\application.png)
**Scale:** 340k samples / 1.8k hrs duration / ~5 TB

> **Status:** The **DH-OmniFace** dataset suite will be publicly available soon on [**Hugging Face**](https://huggingface.co/datasets/jjuik2014/DH-OmniFace)! Stay tuned!

To access the dataset upon release, please follow these steps:

1. **Submit an institutional access request on Hugging Face**: Visit [**jjuik2014/DH-OmniFace**](https://huggingface.co/datasets/jjuik2014/DH-OmniFace), log in with your institutional Hugging Face account, state your research purpose clearly, and agree to the **`dh-facevid-1k` non-commercial research license**. Requests from personal email providers (e.g., Gmail, Outlook) will be rejected.

2. **Await approval & download**: All access requests are manually reviewed to prevent misuse. Once approved and published, files can be downloaded directly via Hugging Face (`huggingface-cli` / `hf` or web interface). If you encounter any issues, contact **fenghe021209@gmail.com**.

**Note:** These video samples are sourced from crowd-sourcing platforms. By downloading and using this dataset, you are required to comply with [**the license agreement**](https://github.com/fenghe12/DH-OmniFace/blob/main/LICENSE). Thank you for your understanding and cooperation.

---

## 🚀 Open-source Plan

Our open-source roadmap is ongoing. We will update the status here as we make progress.

- 🔄 **Phase 1 (Ongoing)**: Release the DH-OmniFace dataset suite on [Hugging Face](https://huggingface.co/datasets/jjuik2014/DH-OmniFace) (available upon institutional access request & non-commercial license approval).
- 🧪 **Phase 2 (Planned)**: Release the FACET benchmark evaluation toolkit and attribute annotation protocols alongside the dataset.


---

## 🎬 Video Samples
### The videos have been cropped and compressed to ensure faster page loading, but this does not reflect the original quality.
### DH-FaceVid-1K
<table class="center" style="border-collapse: collapse; margin: auto;">
  <!-- Row 1: Numeric IDs -->
  <tr>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/000680.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/001106.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/001406.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/001592.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/002148.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/002728.gif" style="width: 100%;"></td>
  </tr>

  <!-- Row 2: Alphanumeric IDs -->
  <tr>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/0s1UUn9aSSw_7.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/39Br2A7lxac_22.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/3lfO6OCqcCA_0.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/BFs-a-hqs2I_9.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/Czb5Ml9VDsI_0.gif" style="width: 100%;"></td>
    <td width="20%" style="border: none; padding: 5px;"><img src="facevid/gifs/GrjEDguF59Q_0.gif" style="width: 100%;"></td>
  </tr>
</table>

### DH-EmoFaceVid  
The emotions include **happy, angry, fearful, disgusted, sad, and surprised**.
<table class="center" style="border-collapse: collapse; margin: auto;">
  <!-- Row 1 -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/001_happy_038.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/021_happy_030.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/002_angry_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/003_angry_037.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/005_fear_003.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/018_fear_51.gif" style="width: 100%;"></td>
  </tr>
  <!-- Row 2 -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/006_disgust_031.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/021_disgust_023.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/018_sad_036.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/045_sad_011.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/044_surprise_010.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="DH-EmoFaceVid/046_surprise_038.gif" style="width: 100%;"></td>
  </tr>
</table>


### DH-ReliFaceVid
<table class="center" style="border-collapse: collapse; margin: auto;">
  <!-- Row 1 -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0001_light1_0001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0001_light2_0001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0001_light5_0005.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0001_light6_0004.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0002_light2_0020.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0003_light1_0011.gif" style="width: 100%;"></td>
  </tr>

  <!-- Row 2 -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0003_light8_0013.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0011_light2_0008.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0014_light3_0012.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/0070_light2_0010.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0006_light6_0009.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0006_light8_0004.gif" style="width: 100%;"></td>
  </tr>

  <!-- Row 3 -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0008_light2_0011.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0009_light3_0006.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0041_light3_0017.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0042_light1_0010.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0051_light3_0008.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-ReliFaceVid/outdoor_0052_light4_0012.gif" style="width: 100%;"></td>
  </tr>
</table>

### DH-LolFaceVid
<table class="center" style="border-collapse: collapse; margin: auto;">
  <!-- New Row with your GIFs -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-LolFaceVid/2024_09_05_14_51_IMG_4368.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-LolFaceVid/VID_20240909_103040.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-LolFaceVid/VID_20240912_134857.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-LolFaceVid/VID20240909085206.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-LolFaceVid/VID20240920152148.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-LolFaceVid/VID20240922151142.gif" style="width: 100%;"></td>
  </tr>
</table>

### DH-DrasFaceVid

<table class="center" style="border-collapse: collapse; margin: auto;">
  <!-- New Row with your GIFs -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-DrasFaceVid/batch_04_004_VID20240823094316.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-DrasFaceVid/batch_04_002_VID20240822115129.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-DrasFaceVid/batch_03_034_VID20240821130848.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-DrasFaceVid/batch_03_033_VID20240821102408.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-DrasFaceVid/batch_02_030_VID20240820142103.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-DrasFaceVid/batch_01_026_VID_20240812084921.gif" style="width: 100%;"></td>
  </tr>
</table>

### DH-MVHeadVid
<table class="center" style="border-collapse: collapse; margin: auto;">
  <!-- Row 1 -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/001_cam3_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/004_cam4_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/004_cam4_002.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/005_cam2_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/006_cam7_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/007_cam2_001.gif" style="width: 100%;"></td>
  </tr>

  <!-- Row 2 -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/007_cam5_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/008_cam4_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/008_cam6_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/009_cam4_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/010_cam5_001.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-MVFaceVid/010_cam8_001.gif" style="width: 100%;"></td>
  </tr>
</table>

### DH-SingleVid

<table class="center" style="border-collapse: collapse; margin: auto;">
  <!-- New Row with your GIFs -->
  <tr>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-SingleVid/dance-pose1.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-SingleVid/dance-pose2.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-SingleVid/gymnastic-pose2.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-SingleVid/scene-pose1.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-SingleVid/yoga-pose1-1.gif" style="width: 100%;"></td>
    <td width="16.6%" style="border: none; padding: 5px;"><img src="subsets/DH-SingleVid/yoga-pose1.gif" style="width: 100%;"></td>
  </tr>
</table>

### 📊 Datasets Comparison

Compared with other datasets, DH-OmniFace has a larger data volume, superior visual quality, and broader attribute coverage.

![Comparison](static/images/img_v3_02r4_cebe0894-d5db-4059-80e3-0f1bb1ba3e9g.jpg) 


---

## 📈 Statistics

Details of each subset.

![Statistics](static/images/img_v3_02r4_88423c55-6652-4cf9-89b0-a19261c1336g.jpg)

---

## ⚙️ Collection Pipeline

![Collection Pipeline](static/images/figure4_cropped.png)


Overview of the data curation pipeline, comprising four main stages: raw data acquisition, video preprocessing, noisy data filtering, and annotation
generation using Qwen2.5-VL and Llama 3, followed by two-stage manual verification.


---

## 🧪 Evaluation Toolkit (FACET Benchmark)

The FACET benchmark evaluation scripts and protocol documentation will be released alongside the dataset suite.

---

## ✒️ Citation

If you find **DH-OmniFace** useful for your research, please consider citing our paper:

```bibtex
@article{feng2026dhomniface,
  title     = {DH-OmniFace: A Large-Scale and Multi-Attribute Dataset Suite for Controllable Face Video Generation},
  author    = {Feng, He and Di, Donglin and Su, Tonghua and Su, Xiu and Wang, Zhongjie and Wu, Xiangqian and Fan, Lei},
  journal   = {IEEE Transactions on Multimedia},
  year      = {2026},
  note      = {Accepted}
}
```
