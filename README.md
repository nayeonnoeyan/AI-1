# 교통약자 주행 환경 위험도 분류 시스템
**Sidewalk Hazard Classification System for Mobility-Impaired Users**

> Mask R-CNN 기반 Instance Segmentation 및 Risk Score 산출

---

## 📌 프로젝트 개요

전방 인도 이미지를 분석하여 휠체어 사용자의 주행 환경 위험도를 자동 분류하는 AI 시스템입니다.
전동휠체어 사용자에게 작은 지형 변화나 장애물도 사고 위험으로 이어질 수 있다는 문제의식에서 출발하였으며,
기존 차량 중심의 자율주행 연구와 달리 교통약자의 이동 가능성을 고려한 인도 환경 위험도 분석에 초점을 맞췄습니다.

---

## 🎯 연구 목표

- 인도 이미지 내 위험 요소를 픽셀 단위로 탐지 (Instance Segmentation)
- 위험 요소의 면적 및 개수 기반 Risk Score 산출
- 위험도 3단계 자동 분류

| 등급 | 기준 | 설명 |
|------|------|------|
| Normal | Risk Score < 0.05 | 안전한 이동 가능 환경 |
| Caution | 0.05 ≤ Risk Score < 0.10 | 주의 필요 환경 |
| Danger | Risk Score ≥ 0.10 | 위험 환경 |

---

## 🗂️ 데이터

- **출처**: AI Hub 「인도보행 영상」 - Surface Masking 데이터
- **활용 규모**: 전체 약 50,000건 중 2,311장 사용 (컴퓨팅 환경 고려)
- **파일 구성**: JPG(원본 이미지), PNG(segmentation mask), XML(polygon annotation)

### 클래스 구성 (총 11개)

| 구분 | 클래스 |
|------|--------|
| 환경 요소 | background, sidewalk, alley, roadway, bike_lane, braille_guide_blocks |
| 위험 요소 | sidewalk_damaged, caution_stairs, caution_manhole, caution_grating, caution_repair_zone |

> 기존 데이터의 `caution_zone` label을 XML attribute 정보를 활용해 위험 요소별로 세분화

---

## 🔧 데이터 전처리

- XML attribute 정보를 기반으로 위험 요소별 segmentation mask 재생성
- 색상 매핑: 계단(빨강), 맨홀(노랑), 배수구(초록), 보수구역(분홍), 파손(주황)
- 색상 → 클래스 ID 변환 → 객체별 분리 → Tensor 변환

---

## 🤖 모델

- **모델**: Mask R-CNN (torchvision, ResNet-50 FPN backbone)
- **Task**: Instance Segmentation
- **선정 이유**: 객체 위치와 픽셀 단위 영역 분리 가능, 위험 요소 면적 계산에 적합

### 학습 설정

| 항목 | 값 |
|------|----|
| Train : Test | 80 : 20 |
| Batch size | 2 |
| Epoch | 5 |
| Learning rate | 0.005 |
| Optimizer | SGD |
| Data Augmentation | RandomHorizontalFlip (p=0.5) |

### 학습 결과

| Epoch | Loss |
|-------|------|
| 1 | 0.8437 |
| 5 | 0.4496 |

---

## 📊 위험도 계산 (Risk Score)

### 위험 요소별 가중치

| 위험 요소 | 영향도 | 가중치 |
|-----------|--------|--------|
| 계단 | 높음 | 0.5 |
| 손상 인도 / 보수 구역 | 중간 | 0.3 |
| 맨홀 / 배수구 | 낮음 | 0.2 |

### 계산 방식

```
면적 점수 = 0.5 × 계단비율 + 0.3 × (손상인도 + 수리구역)비율 + 0.2 × (맨홀 + 배수구)비율
객체 점수 = 동일 가중치로 객체 수 기반 계산 후 0~1 정규화
Risk Score = 면적 점수 × 0.5 + 객체 점수 × 0.5
```

---

## 📈 모델 평가 결과

| 지표 | 값 |
|------|----|
| mAP (IoU 0.50:0.95) | 0.3597 |
| mAP (IoU 0.50) | **0.5172** |
| mAP (IoU 0.75) | 0.3993 |

> IoU 0.50 기준 50% 이상 탐지 성능 확보. 위험 요소 위치 탐지는 가능하나 픽셀 단위 경계 정확도 개선 필요.

---

## 🔗 참고 자료

- [AI Hub 인도보행 영상 데이터](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=189)
- [Training Mask R-CNN on custom dataset using PyTorch (duck00036)](https://github.com/duck00036/Training-Mask-RCNN-on-custom-dataset-using-pytorch)
- [TorchVision Object Detection Finetuning Tutorial](https://docs.pytorch.org/tutorials/intermediate/torchvision_tutorial.html)
- He et al., "Mask R-CNN," ICCV 2017
