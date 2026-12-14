---
title: 노출 및 상호 작용 이벤트 캡처
description: 노출 및 상호 작용 이벤트를 캡처하고 Journey Optimizer 내에서 보고에 사용할 데이터를 준비하세요.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
recommendations: noDisplay, noCatalog
last-substantial-update: 2025-07-18T00:00:00.000Z
jira: KT-18526
exl-id: 7e6014b5-c5a6-467b-8e31-58c5d966464c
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
source-wordcount: '472'
ht-degree: 100%
---
# 노출 및 상호 작용 이벤트 캡처

AJO 의사 결정을 통해 제공된 오퍼의 노출 및 클릭에 대한 보고를 활성화하려면 다음 구성 요소를 설정해야 합니다.
>[!NOTE]
>
> 이러한 사전 요구 사항은 [이전 튜토리얼](https://experienceleague.adobe.com/ko/docs/journey-optimizer-learn/personalizing-offers-with-real-time-weather-data/create-schema-and-dataset)의 스키마 및 데이터 세트 만들기 섹션에서 이미 충족되었습니다.

## &#x200B;1. Adobe Experience Platform(AEP)의 데이터 세트

- **XDM ExperienceEvent** 스키마를 기반으로 하는 데이터 세트

스키마에는 페이지 URL, 레퍼러 등을 캡처하는 `Web Details` 필드 그룹이 포함되어야 합니다.

## &#x200B;2. 데이터 스트림 구성

- Adobe Experience Platform에서 **데이터 스트림**&#x200B;을 만들어야 합니다.
- 모든 Web SDK 이벤트가 올바른 대상으로 제대로 수집되도록 이 데이터 스트림을 위에서 구성한 데이터 세트에 연결해야 합니다.

## &#x200B;3. Adobe Experience Platform 태그 속성

- 이전 단계에서 만든 데이터 스트림을 사용하도록 구성된 AEP Web SDK 확장 기능
- Experience Cloud ID 서비스 구성 완료
- ECID라는 데이터 요소가 속성에 추가됩니다.
- 오퍼가 렌더링되는 사이트에 구현됨


오퍼 성과 보고를 활성화하기 위한 첫 번째 단계는 오퍼가 표시되는 시점(노출)과 클릭되는 시점(상호 작용)을 캡처하는 것입니다. 이러한 이벤트는 Adobe Experience Platform에서 참여도를 측정하고, 클릭률을 계산하고, 오퍼의 효과를 분석하는 기반이 됩니다.

alloy(&quot;sendEvent&quot;) 함수는 Adobe Journey Optimizer(AJO)에서 반환된 오퍼에 대한 사용자의 상호 작용을 기록하는 데 사용됩니다.

sendEvent 페이로드는 이벤트 유형(노출의 경우 decisioning.propositionDisplay, 클릭의 경우 decisioning.propositionInteract), 고유 이벤트 ID, 타임스탬프 및 사용자 ID(identityMap)를 포함하여 오퍼 상호 작용을 캡처합니다. 또한 정확한 기여도 분석을 위해 추적 토큰과 함께 표시되거나 클릭된 오퍼(제안) 목록이 포함됩니다. 이 구조를 통해 Adobe Journey Optimizer에서 개인화된 오퍼의 성과를 보고하고 최적화할 수 있습니다.

다음 두 가지 유형의 상호 작용 이벤트가 캡처됩니다.

## 노출 이벤트

오퍼가 페이지에 렌더링되어 사용자에게 표시되면 노출이 발생합니다. 이 이벤트는 decisioning.propositionDisplay 이벤트 유형을 사용하여 추적됩니다.


```javascript
 alloy("sendEvent", {
            xdm: {
              _id: generateUUID(),
              timestamp: new Date().toISOString(),
              eventType: "decisioning.propositionDisplay",
              identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "authenticated",
                      primary: true
                    }]
                  },
              _experience: {
                decisioning: {
                  propositionEventType: {
                    display: 1
                  },
                    propositionAction: {
                            id: offerId,
                            tokens: [trackingToken]
                  },
                  
                   propositions: window.latestPropositions
                  
                }
              }
            }
          });
        }
```

## 오퍼 상호 작용

사용자가 렌더링된 오퍼 내의 클릭 유도 문구(CTA)를 클릭하면 상호 작용이 기록됩니다. 이 이벤트는 decisioning.propositionInteract 이벤트 유형을 사용하여 추적됩니다.

```javascript
alloy("sendEvent", {
                xdm: {
                  _id: generateUUID(),
                  timestamp: new Date().toISOString(),
                  eventType: "decisioning.propositionInteract",
                  identityMap: {
                    ECID: [{
                      id: _satellite.getVar("ECID"),
                      authenticatedState: "ambiguous",
                      primary: true
                    }]
                  },
                  _experience: {
                    decisioning: {
                      propositionEventType: {
                        interact: 1
                      },
                      propositionAction: {
                        id: offerId,
                        tokens: [trackingToken]
                      },
                       propositions: window.latestPropositions
                    }
                  }
                }
              })
```

Adobe Journey Optimizer에서 정확한 오퍼 보고를 수행하려면 클릭 및 노출 이벤트에 제안을 포함하는 것이 필수적입니다. 이러한 제안은 사용자에게 실제로 표시된 오퍼를 정확하게 나타내므로 Adobe에서 사용자 상호 작용(예: 노출 또는 클릭)을 시스템에서 내린 특정 의사 결정에 귀속시킬 수 있습니다.

제안 내의 각 오퍼에는 Adobe에서 생성한 고유 식별자인 추적 토큰이 포함됩니다. 이 토큰은 해당 클릭 또는 노출 이벤트에서 수신한 그대로(변경 없이) 전달되어야 합니다. 추적 토큰이 일치하면 Adobe에서 사용자 액션을 올바른 오퍼 의사 결정과 정확하게 연결할 수 있으므로 다운스트림 보고 및 AI 기반 최적화가 가능합니다.
