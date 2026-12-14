---
title: AJO 의사 결정을 통해 전달되는 Adobe Journey Optimizer(AJO) 오퍼의 빈도 상한 설정 구현
description: 이 튜토리얼에서는 AJO 의사 결정을 통해 제공되는 오퍼에 빈도 상한 설정을 활성화하여 기존 Adobe Journey Optimizer(AJO) 구현을 확장합니다. 빈도 상한 설정에 사용되는 노출 및 상호 작용 이벤트를 캡처하는 방법을 설명합니다.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: ae74485f-9ea1-428d-9c07-5db0c5cf93fb
product_v2:
  - id: cb954087-f4fc-4456-afb9-e939cabcdc79
    internal-label: Journey Optimizer
feature_v2:
  - id: a984631b-2bae-4860-9b15-69c41a799dcb
    internal-label: APIs and SDKs
subfeature_v2:
  - id: a7a194a0-75e2-4913-8a83-14714fbf68e6
    internal-label: Decisioning API
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: d4f3ee0d644b4f962763e6807f014efe132a9a05
workflow-type: ht
source-wordcount: '214'
ht-degree: 100%
---
# AJO 의사 결정을 통해 전달되는 Adobe Journey Optimizer(AJO) 오퍼의 빈도 상한 설정 구현

이 튜토리얼에서는 사용자가 일정 기간 동안 동일한 오퍼를 보는 빈도를 제어하기 위해 Adobe Journey Optimizer의 오퍼에 빈도 상한 설정을 적용하는 방법을 보여 줍니다.

이 튜토리얼에서는 [날씨 조건에 따른 오퍼 개인화 튜토리얼](https://experienceleague.adobe.com/ko/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/introduction)에 따라 AJO 캠페인을 이미 설정했다고 가정합니다.

Adobe Web SDK를 통해 decisioning.propositionDisplay 및 decisioning.propositionInteract 이벤트를 캡처하고 이를 Adobe Experience Platform(AEP)의 XDM 스키마에 매핑하면 Adobe Journey Optimizer에서 오퍼 노출 및 상호 작용을 정확하게 추적할 수 있으므로 빈도 상한 설정을 통해 사용자에게 오퍼가 표시되는 빈도를 제한할 수 있습니다.

## 이 튜토리얼의 사전 요구 사항

계속하기 전에 의사 결정을 사용하여 웹 표면에 오퍼를 실제로 제공하고 있는 유효한 Adobe Journey Optimizer 캠페인이 있는지 확인하세요.

이 튜토리얼에서는 오퍼 전달이 이미 정상적으로 작동하고 있다고 가정하며, 빈도 상한 설정의 동작을 구성하고 검증하는 데에만 중점을 둡니다.




