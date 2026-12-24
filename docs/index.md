# From close-up to field: do transformers or CNNs hold up better when a scouting robot looks at rice?

**Group research project, Computer Vision & Perceptive AI, Vietnamese-German University**
Lecturer: Thanh-Sach Le
Milestone: **G1, group and research proposal**, 24 December 2026
Status: proposed topic, awaiting the lecturer's approval. No experiment has been run yet.

[Repository README](https://github.com/DangTuCS/rice-field-perception)

## 1. Team

| Member | Planned responsibility |
|---|---|
| Nguyễn Tiến Khoa | Data: download, duplicate check, class mapping, splits |
| Võ Tự Đức | Models: matched CNN and transformer backbones |
| Trịnh Đức Lộc | Training and evaluation: reproduction run, metrics, timing |
| Trần Đăng Tư | Analysis and integration: robustness tests, failure cases, results page |

Every member also reads one paper closely for G2, reviews another member's code, and must be able to explain the whole project.

## 2. Problem and why it matters

A field-scouting robot or drone photographs rice plants and must decide, from each photo, which disease is present. Its camera sees whole leaves, cluttered backgrounds, changing light and motion blur. Many public training images are much easier: the lesion is already cropped and centred.

A model can therefore score very well on its own test set and still fail in the field. Mohanty et al. [1] reported 99.35% accuracy on held-out images from the same collection, but 31.4% on images taken under different conditions. For a robot, that gap means spraying healthy plants or missing sick ones.

**Task.** Single-label image classification of four rice diseases: bacterial leaf blight, blast, brown spot and tungro.

**Scope.** We study the perception module only. We do not build or drive a robot; we test the classifier under conditions that such a robot would meet.

## 3. The gap we want to study

Two recent preprints reach different conclusions about whether transformers transfer better than CNNs.

| Study | Finding | Why the question stays open |
|---|---|---|
| Benabbas et al., 2025 [2] | Trained on PlantVillage potato images and tested on field images, ViT-B/16 reached 61.41% macro-F1 and ResNet50 30.15% | ViT-B/16 has 86M parameters and ResNet50 has 25.5M. The much smaller Swin-T (28M) reached only 35.19%, so model size and architecture are mixed together |
| Paul, 2026 [3] | Across three Bangladeshi rice datasets, a DINOv2 ViT collapsed as much as the CNNs did | The ViT was a frozen feature extractor with a linear classifier, while the CNNs were fine-tuned, so the training method also differed |

We propose to compare the two families on rice **with matched parameter counts and one shared training protocol**.

## 4. Draft research question and hypothesis

These are drafts; G3 will fix them.

- **RQ1.** With matched size and training, does a transformer lose less macro-F1 than a CNN when moving from cropped close-ups to whole field photos of rice?
- **H1.** The transformer's drop is smaller than the CNN's in each of three random seeds. If it is not, H1 is not supported.
- **RQ2.** Does stronger augmentation reduce the drop more than changing the architecture does?

A negative answer is also a useful result, because it would agree with [3] under a fairer comparison.

## 5. Datasets

| Dataset | Role | Facts |
|---|---|---|
| Rice Leaf Disease Image Samples (Sethy et al.) [4] | Source domain: close-ups | 5,932 images, 4 classes, Odisha, India. 300×300 patches of the diseased region, cut from larger photos |
| Paddy Doctor (Petchiammal et al.) [5] | Target domain: field photos; also the benchmark we reproduce | 16,225 smartphone images from real fields in Tamil Nadu, India; 12 diseases plus healthy leaves |

All four source classes also exist in Paddy Doctor, so the class mapping is direct.

**Known risks.** Patches cut from the same photo may be near-duplicates, so we will group similar images before splitting. The two datasets differ in crop, camera, place and season at the same time, so we can measure the total drop but cannot blame it on one cause.

## 6. Plan for the experiment

1. **Reproduce.** Fine-tune an ImageNet-pretrained ResNet34 on Paddy Doctor and compare with the published 97.50% F1 [5]. The paper gives the split ratio, image size, augmentation, learning rate, batch size and number of epochs. In its table recall equals accuracy, which suggests weighted averaging, so we will report both weighted and macro F1.
2. **Compare.** Train matched pairs on the close-ups and test on both domains:
   - ResNet-34 and DeiT-S, about 22M parameters each (required);
   - ConvNeXt-T and Swin-T, about 28M parameters each (if compute allows).
3. **Probe.** Repeat with stronger augmentation, and test under simulated motion blur, low light and partial occlusion.

**Measures.** Macro-F1 (main), per-class recall, confusion matrix, drop between domains, parameter count and inference time. Three seeds, reported as mean and standard deviation.

## 7. Schedule

| Date | Milestone |
|---|---|
| 24 December 2026 | G1. Proposal (this page) |
| 14 January 2027 | G2. Review of 8 to 12 papers, close reading of at least three |
| 21 January 2027 | G3. Final research questions and experimental design |
| 17 February 2027 | G4. Reproduction and first results |
| 2 March 2027 | G5. Full report, PDF, code and video |
| 3–4 March 2027 | G6. Presentation and defence |

## 8. Relation to our Deep Learning project

The same team plans a rice leaf project in the Deep Learning course. That project builds a multi-task U-Net from scratch, to segment lesions and estimate severity. This one compares published pretrained classifiers under domain shift. The research question, models, experiments and report are separate. We ask both lecturers to confirm that sharing the application area and a source dataset is acceptable.

## 9. Relevant papers

1. S. P. Mohanty, D. Hughes, M. Salathé. *Using Deep Learning for Image-Based Plant Disease Detection.* 2016. [arXiv:1604.03169](https://arxiv.org/abs/1604.03169)
2. W. Benabbas, M. Brahimi, S. Akhrouf, B. Fortas. *Rethinking Plant Disease Diagnosis: Bridging the Academic-Practical Gap with Vision Transformers and Zero-Shot Learning.* Preprint, 2025. [arXiv:2511.18989](https://arxiv.org/abs/2511.18989)
3. A. Paul. *Cross-Dataset Generalization of Bangladeshi Rice Leaf Disease Classifiers: Benchmark, Diagnosis, and Mitigation.* Preprint, 2026. [arXiv:2609.31709](https://arxiv.org/abs/2609.31709)
4. P. K. Sethy, N. K. Barpanda, A. K. Rath, S. K. Behera. *Deep feature based rice leaf disease identification using support vector machine.* Computers and Electronics in Agriculture 175, 105527, 2020. [doi:10.1016/j.compag.2020.105527](https://doi.org/10.1016/j.compag.2020.105527). Data: [doi:10.17632/fwcj7stb8r](https://data.mendeley.com/datasets/fwcj7stb8r)
5. Petchiammal A, Briskline Kiruba S, D. Murugan, Pandarasamy A. *Paddy Doctor: A Visual Image Dataset for Automated Paddy Disease Classification and Benchmarking.* CODS-COMAD 2023, 203–207. [arXiv:2205.11108](https://arxiv.org/abs/2205.11108). Data: [IEEE DataPort](https://ieee-dataport.org/node/10108)

## 10. AI Disclosure Statement

Claude (Anthropic) was used to search for literature, check bibliographic details against arXiv and Crossref, suggest the research question, and draft this page. The team is responsible for reviewing the content and will update this statement at every milestone. No experimental results are reported here.
