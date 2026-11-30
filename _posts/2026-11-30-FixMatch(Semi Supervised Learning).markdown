---
layout: post
title: "Semi Supercised Learning - FixMatch Model"
date: 2026-11-30
---

# FixMatch 
SSL(Semi Supervised Learning)에 쓰이는 모델로써, 약한 agumentation을 통해 라벨을 생성하고 강한 agumentation을 통해 이 값을 예측하는 것이 핵심 방법론이다. 대표적으로 다음과 같은 두가지 핵심 방법론이 존재한다.

- Pseudo-labeling(= self training) : 모델이 예측한 class를 그대로 라벨에 적용한다.
- Consistency regularization : 입력이 바뀌어도 예측은 항상 같아야한다는 원리에서 출발한다.

## Pseudo Labeling 
예측의 argmax(hard label)를 라벨로 쓰되, 최대 확률이 임계값 이상일 때만 쓴다. 결국 예측을 확신있게 만드는 효과 즉, entropy minimization과 비슷해진다.

## Consistency regularization 
같은 이미지를 두 번 랜덤 증강해서 넣었을 때 두 예측의 차이를 줄여 증강과 모델 모두 랜덤ㅇ리ㅏ 두값이 실제로 다르다.

# Fixmatch 알고리즘
·