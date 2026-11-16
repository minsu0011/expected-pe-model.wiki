# 후보 선택과 제외 근거

## Prefix 일관성과 fallback

미래 행을 덧붙여도 이미 계산한 과거 상태·배수는 같아야 합니다. 추정이 실패한 block은 사전에 정한 v0.4 계산으로 돌아갑니다. C4의 실입력 연결에서는 이 두 조건이 충족되지 않았습니다.

동결 실험에서 후보로 남긴 판단과 실입력 연결 거부는 평가 범위가 다릅니다. 후자의 결과에 맞춰 IRLS 상한·허용오차·fallback·shrink를 바꾸지 않았습니다.

## 고정 consensus 대조군

C3의 고정 consensus는 학습 없이도 얻을 수 있는 조정이다. C1의 예산, C2의 confidence, C4의 강건 상태, C5의 sequence가 각각 추가한 정보가 무엇인지 구분하는 기준이 된다.

## 기준 모델 유지

후보의 목적·stress·입력 정보 집합이 다르고 corrected stress와 실입력 검증이 남아 있다. 독립적인 승격 근거가 없는 상태에서 더 최신 이름이라는 이유로 runtime을 바꾸지 않았다.

후보의 현재 역할은 [registry](https://github.com/minsu0011/expected-pe-model/blob/main/MODEL_REGISTRY.json)에 기록합니다.
