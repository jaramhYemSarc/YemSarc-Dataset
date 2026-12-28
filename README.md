# YemSarc: A Multimodal Benchmark Dataset for Sarcasm Detection in Yemeni and Related Arabic Dialects

## 📌 Overview

**YemSarc** is the first multimodal (text, audio, and video) benchmark dataset for sarcasm detection in Yemeni dialectal Arabic and related Arabic dialects.

It comprises **630 balanced utterances** (315 sarcastic, 315 non-sarcastic) drawn from naturally occurring conversational exchanges across **eight Arabic dialects**: six Yemeni sub-dialects (Mahwiti, Ibbi, Adeni, Sanaani, Dhamari, Taizzi) alongside Egyptian and Saudi Arabic.

Each target utterance is paired with its preceding conversational context and is represented across three synchronized modalities:

- 📝 **Text**: Written transcript (Arabic).
- 🔊 **Audio**: Extracted speech segments.
- 🎥 **Video**: Frame sequences.

## 📂 Dataset Structure

The dataset (`YemSarc_Release/`) is organized as follows:

- **`data/YemSarc_FINAL_v2.csv`**: The master metadata file containing **15 fields** — `No`, `Utterance_ID`, `Target_Utterance`, `Utterance_Speaker`, `Dialects`, `Gender`, `Context_Utterance_Combined`, `Context_Speaker_IDs`, `Context_Audio_Path`, `Context_Frames_Path`, `Show`, `Sarcasm_Label`, `Combined_Text_For_XLMR`, `Final_Audio_Path`, `Final_Frames_Folder`.
- **`data/YemSarc_id_mapping.csv`**: Maps `v2` IDs to original dataset IDs.
- **`data/YemSarc_removed_ids.csv`**: Lists the 60 IDs removed from the 690 candidate utterances.
- **`data/annotation/`**: `Result_1.xlsx`, `Result_2.xlsx`, `Result_3.xlsx` (annotator-created annotations, CC BY-NC 4.0).
- **`features/`**: Derived feature representations — text (`target_features.pt`, `context_features.pt`), audio (`target_audio_features_v2.npy`, `context_audio_features_v2.npy`), and video (`target_video_features_v2.npy`, `context_video_features_v2.npy`).
- **`partitions/`**: Speaker-grouped partitions (10 repetitions, 5 outer folds) — `partitions.csv`, `partition_seeds.json`, `partition_report.csv`.
- **`code/`**: Feature extraction, audit, preparation, partition, evaluation, and analysis scripts (`00_audit_final_v2.py`, `02_Extract_Text_Features.ipynb`, `03_extract_video_features.py`, `04_extract_audio_features_v2.py`, `10_prepare_data.py`, `11_make_partitions.py`, `12_run_evaluation.py`, `13_analyze_and_tables.py`, `yemsarc_common.py`).
- **`results/`**: Evaluation results across **47 systems** (`results_all_systems.csv`), out-of-fold predictions (`predictions.zip`), LaTeX tables (`latex/`), and audit outputs (`audit_v2/`).

**Not included in this deposit**: raw and segmented audio/video files and extracted video frames (third-party copyright); available from the corresponding author upon reasonable request, strictly for non-commercial academic verification.

## 🏗️ Construction & Annotation

The dataset was constructed from two widely popular Yemeni comedic drama series (*Bayt Al-Madaliz* and *Khuruj Nihai*). Annotation was carried out through a structured three-phase protocol by three annotators. The independent first-phase inter-annotator agreement is **Fleiss' κ = 0.6698**. The post-consensus agreement (κ = 0.7473) is reported for completeness only and is not independent.

## 📜 License

This dataset is licensed under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license. It is intended for non-commercial academic research purposes.

## 🔗 Permanent Repositories & DOI

For long-term archiving and citation, the dataset is available at:

- **Mendeley Data (Version 2)**: https://doi.org/10.17632/n2bp7yfmr7.2
- **Mendeley Data (Version 1)**: https://doi.org/10.17632/n2bp7yfmr7.1
- **Zenodo**: https://doi.org/10.5281/zenodo.23622433

The official archived version with DOI is the Mendeley Data Version 2 record above.

## 📖 Citation

If you use this dataset in your research, please cite our manuscript:

> Jaramh, R., Al-Gaphari, G., & Al-Ansi, I. A. (2026). *YemSarc: A Multimodal Benchmark Dataset for Sarcasm Detection in Yemeni and Related Arabic Dialects*. [Manuscript submitted for publication].

## 📧 Contact

For any questions or inquiries, please contact: **Radwan Jaramh** (Corresponding Author)

- Email: radwan@alqadaeh.com
- Institution: Sana'a University, Yemen
