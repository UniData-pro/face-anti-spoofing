# Face Antispoofing dataset for recognition systems

Genuine selfie photos and selfie videos from **170+ countries**, recorded on **13,500+ phone models**. Each of the **43,670 sets** pairs one selfie photo with one short video in which the person turns their head. The dataset has no attacks: it is the real-face class for **liveness detection**, **face anti-spoofing** and **KYC** models. - **[Get the full dataset](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing)**

## Example

![Example](assets/Anti-Spoofing_Real_Videos_Dataset_example_set8.jpg)

*One set: the selfie photo (left) and frames from the selfie video (right).*

## Dataset at a glance

| Characteristic | Data |
|---|---|
| People | 43,670 |
| Sets | 43,670 |
| Files | 87,340 (43,670 photos + 43,670 videos) |
| Set contents | 1 selfie photo (JPG) + 1 selfie video (MP4 / MOV) |
| Video content | The person looks at the camera, then turns the head right, left, up and down |
| Countries | 170+ |
| Devices | 13,500+ phone models |
| Video duration | Median 9.3 s, mean 10.3 s |
| Video resolution | 480×360 to 1920×1080 |
| Collection | Recorded by contributors on their own phones via crowdsourcing platforms |

## Demographics

![Statistics](assets/Anti-Spoofing_Real_Videos_Dataset_statistics.png)

- **Gender:** male 65.5%, female 34.5%
- **Age:** 6–76, median 26; 79.7% of people are 18–34
- **Ethnicity:** Hispanic 28.5%, European 20.3%, South Asian 18.6%, African 17.0%, Middle Eastern 5.5%, East Asian 5.1%, Asian (no subregion) 2.2%, not stated 2.8%

## Metadata

| Field | Description |
|---|---|
| set_id | Unique ID of the set |
| worker_id | ID of the person |
| age | Age in years |
| gender | Gender reported by the person |
| gender_ai | Gender predicted by a model from the photo |
| country | Country of the person |
| ethnicity | Ethnicity of the person |
| phone_model | Phone used for recording, as entered by the person |
| image_resolution | Photo size, width × height in px |
| face_resolution | Size of the face area in the photo, width × height in px |
| video_duration | Video length in seconds |

The preview CSV uses a simplified one-row-per-set format.

## Preview structure

- `files/<set_id>/selfie.jpg` — selfie photo
- `files/<set_id>/video.mp4` or `video.MOV` — selfie video
- `antispoofing.csv` — metadata for the 10 preview sets

## Use cases

- Genuine (no attack) class for liveness detection and face anti-spoofing models
- False rejection rate by age, ethnicity and phone model
- Face recognition and face verification on phone selfies
- KYC and remote identity verification with active liveness (head turns)

## 💵 Buy the Dataset

This is a preview of 10 sets. To get the full dataset, [contact us](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing) to discuss your requirements and pricing.

## Similar Datasets

1. [iBeta Level 1 Dataset](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing)
2. [iBeta Level 2 Dataset](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing)
3. [Anti-Spoofing Replay Phone Videos Dataset](https://unidata.pro/datasets/anti-spoofing-replay-phone-videos/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing)
4. [Anti-Spoofing Replay PC Videos Dataset](https://unidata.pro/datasets/anti-spoofing-replay-pc-videos/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing)
5. [Synthetic Passports Dataset](https://unidata.pro/datasets/synthetic-passports/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing)
6. [Selfie with ID Dataset](https://unidata.pro/datasets/selfie-with-id/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing)

## 🌐 [UniData](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github&utm_medium=referral&utm_campaign=face-anti-spoofing) provides high-quality datasets, content moderation, data collection and annotation for your AI/ML projects
