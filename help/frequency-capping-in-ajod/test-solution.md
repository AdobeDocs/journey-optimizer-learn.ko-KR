---
title: 솔루션 테스트
description: 오퍼의 노출 및 클릭 이벤트를 캡처할 수 있는 간단한 웹 페이지를 만드세요.
feature: Decisioning
role: User
level: Beginner
doc-type: Tutorial
last-substantial-update: 2025-07-18T00:00:00.000Z
recommendations: noDisplay, noCatalog
jira: KT-18526
exl-id: 6b6c66d3-218d-4f5b-adb0-a2eca05989ab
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
source-wordcount: '241'
ht-degree: 100%
---
# 솔루션 테스트

## 샘플 에셋 배포

Node.js가 설치되어 있지 않으면 다운로드하고 [여기에서 설치하세요](https://nodejs.org/).

다음을 실행하여 설치되었는지 확인하세요.

`node -v`

`npm -v`

## 프로젝트 폴더 설정

다음 명령을 사용하여 샘플 앱을 위한 새 디렉터리를 만드세요.

`mkdir frequency-capping `

`cd frequency-capping `

## 프로젝트 초기화

`npm init -y`

## 필요한 프레임워크 설치

`npm install express`

## 에셋 파일 복사

* [server.zip](assets/server.zip)의 압축을 풀고 콘텐츠를 `frequency-capping` 폴더에 넣으세요.
* [public.zip](assets/public.zip)의 콘텐츠를 &#39;frequency-capping&#39; 폴더에 추출하세요.

## JavaScript 파일에서 표면 URL 업데이트

`public\scripts`에 있는 `frequency-capping.js`을(를) 열고 캠페인에 사용된 채널 구성과 일치하도록 surfaces 속성을 업데이트하세요

## Node.js 서버 시작

`c:\frequency-capping` 폴더로 이동하세요. `node server.js` 명령을 실행하여 포트 3000에서 Node.js 서버를 시작하세요.


## Adobe Experience Platform 태그 속성 업데이트

`public` 폴더에 있는 `frequency-capping.html` 파일을 텍스트 편집기에서 열고, 스크립트 태그를 이 튜토리얼의 이전 단계에서 만든 Adobe Experience Platform 태그 속성의 스크립트 태그로 바꾸세요. 파일을 반드시 저장하세요.

```
<script src="https://assets.adobedtm.com/AEM_TAGS/launch-ENabcd1234.min.js" async></script>
```

## 오퍼와 상호 작용

* 선호하는 브라우저에서 [웹 페이지](http://localhost:3000)를 여세요.
* 오퍼와 상호 작용
* 페이지 새로 고침
* 빈도 상한 설정 규칙에 따라 새 오퍼가 표시될 것입니다.

## 보고서 보기

* Journey Optimizer에 로그인
* 여정 관리 -> 캠페인으로 이동하세요.
* 캠페인을 클릭한 다음 보고서 메뉴에서 적절한 보고서를 선택하세요.
