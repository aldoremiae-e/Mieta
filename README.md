# 미에타!

**미에타(見えた)**는 일본어로 **"보였다!"**라는 뜻이에요.  
물빛에 바랜 바닷속 추억을 선명하게 밝혀 드려요 💎

- 앱 주소: https://aldoremiae-e.github.io/Mieta/
- 수중 사진 색보정 웹앱 (사진 여러 장 · 영상 · AI 영역별 색복원 · 손가락 부분 보정 · 코발트 선명 V1)

## 🌊 코발트 선명 (AI · V1)
원클릭으로 WaterNet AI 색복원 → 코발트 커브 → CRISP V1 선명 보정까지 한 번에 적용해요. 결과는 원본 해상도 그대로예요.

### AI 모델 라이선스 고지
이 앱은 아래 오픈소스 모델을 ONNX로 변환해 브라우저에서 실행합니다 (모델 파일 `waternet.onnx`, 약 4.37 MB).

```
WaterNet (ONNX conversion) — MIT License
Copyright (c) 2022 tnwei (https://github.com/tnwei/waternet)
Based on: Li et al., "An Underwater Image Enhancement Benchmark Dataset and Beyond", IEEE TIP 2019.
```

- 원본 코드: https://github.com/tnwei/waternet (MIT, commit 2091896881fe0dfa5fb96007f29021a6067259cb)
- 가중치: tnwei/waternet "Training replication results"의 `replicated-waternet-256x256-20220529.pt`를 FP32 opset 17 ONNX로 변환
- 학습 데이터: UIEB (Li Chongyi 연구실 공개 데이터셋, 학술 목적 안내)
