---
title: AJO 캠페인의 빈도 상한 설정 활성화
description: Adobe Journey Optimizer의 빈도 상한 설정은 개별 오퍼 수준에서 적용되며, 오퍼 노출 이벤트와 클릭 이벤트를 모두 캡처하는 것을 기반으로 합니다. 이를 위해서는 Adobe Web SDK를 사용하여 decisioning.propositionDisplay 및 decisioning.propositionInteract 이벤트를 추적하고 Adobe Experience Platform의 업데이트된 XDM Experience Event 스키마에 이러한 이벤트를 매핑해야 합니다.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2026-01-21T00:00:00.000Z
jira: KT-18526
exl-id: 34027499-0037-4ea1-813b-51be15eafe24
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
source-wordcount: '230'
ht-degree: 100%
---
# AJO 캠페인의 빈도 상한 설정 활성화

오퍼에 빈도 상한 설정을 적용하려면 다음 단계를 완료하세요.

## 이벤트 스키마 업데이트

* 표시된 대로 필드 그룹을 추가하여 기존 이벤트 스키마를 업데이트하세요.
* ![이벤트 스키마](assets/schema.png)

## 오퍼의 빈도 상한 설정 업데이트


* ![오퍼](assets/offer-capping.png)

## 오퍼에 추적 토큰 추가

대체 오퍼를 추가하여 캠페인에 사용된 의사 결정 정책을 편집하세요.
![대체](assets/fallback.png)

왼쪽 탐색 메뉴에서 결정 정책 아이콘을 클릭하고 의사 결정 트리를 드릴다운하여 itemID와 trackingToken을 선택하면 trackingToken과 ItemID를 추가할 수 있습니다.

아래와 같이 오퍼가 포함된 div에 항목 ID와 추적 토큰을 추가하세요.
![id-and-tracking-token](assets/id-and-tracking-token.png)

이렇게 하면 렌더링된 각 오퍼에 데이터 추적 토큰이 포함됩니다. 이 토큰은 노출 및 클릭 이벤트를 정확하게 추적하는 데 필수적입니다.


수정된 캠페인을 활성화하세요.


## 노출 및 추적 이벤트 전송

Adobe Web SDK를 사용하여 오퍼 노출 및 상호 작용 이벤트를 캡처하고 Adobe Experience Platform으로 전송하도록 기존 JavaScript 코드를 수정하세요. [여기에 제공된 샘플 코드를 참조하세요.](capture-impression-click-events.md)
