---
title: "AI로 서비스 이관하기 (1) - 에이전트에게 맡긴 것과 끝내 못 맡긴 것"
description: "단독형 MES를 SaaS 테넌트로 옮기면서 AI 에이전트에게 분석과 설계와 스크립트를 맡겼다. 맡기기 전에 정한 네 가지 금지 규칙이 결과를 갈랐다."
date: 2026-11-26 09:00:00 +0900
categories: [AI 활용, 서비스 이관]
tags: [ai-agent, migration, multi-tenant, postgresql]
---

<link rel="stylesheet" href="{{ '/assets/css/fmes-migration.css' | relative_url }}">

<div class="fm-hero">
  <span class="fm-hero-tag">service-migration · 전체 요약</span>
  <div class="fm-hero-title">기능 69개를 에이전트가 판정했고<br><em>공통 코드는 한 줄도 바꾸지 않았다</em></div>
  <p class="fm-hero-desc">한 고객사가 단독으로 쓰던 MES를 여러 고객사가 함께 쓰는 SaaS로 옮겼다. 코드를 읽고 운영 DB를 뒤지고 매핑표와 SQL을 쓰는 일은 전부 AI 에이전트가 했다. 나는 에이전트가 틀리는 지점을 미리 막는 규칙을 설계하고 업무 판단만 직접 내렸다.</p>
  <div class="fm-hero-meta">
    <div>옮긴 쪽<b>단독형 MES · MySQL</b></div>
    <div>받는 쪽<b>멀티테넌트 SaaS · PostgreSQL</b></div>
    <div>범위<b>기준정보 · 주문 · 출하/배송</b></div>
    <div>현재<b>로컬 리허설 완료</b></div>
  </div>
</div>

<div class="fm-kpis">
  <div class="fm-kpi"><div class="fm-kpi-label">기능 판정</div><div class="fm-kpi-value">69<small>개</small></div><div class="fm-kpi-note">그중 그대로 일치한 것은 15개</div></div>
  <div class="fm-kpi is-hl"><div class="fm-kpi-label">공통 코드 변경</div><div class="fm-kpi-value">0<small>건</small></div><div class="fm-kpi-note">판단 59건 전부 테넌트 이하로 해결</div></div>
  <div class="fm-kpi"><div class="fm-kpi-label">이관 전 제외</div><div class="fm-kpi-value">4<small>화면</small></div><div class="fm-kpi-note">실데이터로 미사용 확인</div></div>
  <div class="fm-kpi"><div class="fm-kpi-label">독립 검증 적발</div><div class="fm-kpi-value">8<small>건</small></div><div class="fm-kpi-note">조합 573개 중 주문 불가</div></div>
</div>

## 에이전트에게 "이관해 줘"라고만 하면 생기는 일

이번 일은 에이전트가 잘할 법한 작업이었다. 읽을 코드가 많고 비교할 테이블이 많고 써야 할 SQL이 길다. 실제로 맡겨 보면 결과물도 빨리 나온다.

문제는 그 결과물이 **대체로 그럴듯하고 군데군데 틀리다**는 것이다. 그리고 이관은 틀린 지점이 컷오버 당일에 드러난다.

그래서 작업을 맡기기 전에 역할을 먼저 갈랐다.

<div class="fm-split">
  <section class="fm-yes">
    <h3>에이전트에게 맡긴 일</h3>
    <ul>
      <li>양쪽 소스를 호출 순서대로 읽고 기능 69개의 대응을 찾는 일</li>
      <li>운영 DB에 읽기 전용으로 붙어 상태 분포와 실사용을 세는 일</li>
      <li>갭마다 해결 등급과 전용 구현 설계를 제안하는 일</li>
      <li>매핑표와 추출·변환·적재 SQL을 쓰고 로컬에서 돌려 보는 일</li>
    </ul>
  </section>
  <section class="fm-no">
    <h3>끝내 맡기지 않은 일</h3>
    <ul>
      <li>다른 고객사에 영향이 가는 공통 코드 변경</li>
      <li>운영 DB에 쓰는 모든 작업</li>
      <li>옮길지 말지를 정하는 업무 판단</li>
      <li>코드 근거 없이 "같다"고 결론 내리는 일</li>
    </ul>
  </section>
</div>

## 틀리는 지점마다 장치를 하나씩 박았다

맡긴 일 안에서도 에이전트가 반복해서 빠지는 함정이 있었다. 함정마다 작업 지침에 문장을 한 줄씩 넣었다. 추상적인 당부가 아니라 **산출물 양식에 칸을 만드는 방식**이었다. 칸이 비면 다음 단계로 못 간다.

<div class="fm-traps">
  <div class="fm-trap">
    <div class="fm-trap-head"><span>함정 1</span>이름이 비슷한 테이블을 찾아 짝을 지어 놓고 "일치"라고 적는다</div>
    <div class="fm-trap-body"><span>넣은 장치</span>후보표 제목에 "미검증"을 붙여 결론으로 쓰지 못하게 했다. 일치 판정에는 진입점부터 구현체까지 읽은 코드 근거를 반드시 달게 했다.</div>
    <div class="fm-trap-foot">69개 중 일치는 <b>15개</b>뿐이었다</div>
  </div>
  <div class="fm-trap">
    <div class="fm-trap-head"><span>함정 2</span>갭이 보이면 가장 빠른 길인 공통 코드 수정으로 바로 내려간다</div>
    <div class="fm-trap-body"><span>넣은 장치</span>해결 방법을 표준 · 설정 · 전용 · 공통 · 제외 다섯 등급으로 나눴다. 아래로 내려갈 때마다 "위 등급 불가 사유" 칸을 채우게 했다.</div>
    <div class="fm-trap-foot">판단 59건 중 공통 변경 <b>0건</b></div>
  </div>
  <div class="fm-trap">
    <div class="fm-trap-head"><span>함정 3</span>화면이 존재하면 쓰이는 기능이라고 전제하고 전부 옮기려 한다</div>
    <div class="fm-trap-body"><span>넣은 장치</span>기능마다 운영 DB의 상태 분포와 마지막 사용 일자를 세게 했다. 개인정보는 출력 금지였고 샘플은 다섯 건까지만 마스킹해서 봤다.</div>
    <div class="fm-trap-foot">쓰지 않는 화면 <b>4개</b>를 사전 제외</div>
  </div>
  <div class="fm-trap">
    <div class="fm-trap-head"><span>함정 4</span>자기가 만든 매핑을 자기가 검증하면 전부 통과시킨다</div>
    <div class="fm-trap-body"><span>넣은 장치</span>매핑을 작성한 맥락을 공유하지 않은 별도 에이전트에게 검증을 맡겼다. 앞 단계를 틀렸다고 가정하고 원본과 대조하게 했다.</div>
    <div class="fm-trap-foot">주문 불가 조합 <b>8건</b> 적발</div>
  </div>
</div>

## 장치가 실제로 건진 장면 세 가지

### 이름이 같은데 구조가 다르다

판매가는 양쪽 모두 기능과 테이블이 있다. 테이블 이름만 보면 일치다. 호출 순서대로 읽게 하니 전혀 다른 물건이었다.

| | 기존 MES | 새 SaaS |
|---|---|---|
| 구조 | 상품그룹 → 그룹 단가 → 거래처 단가 3단 | 거래처 × 품목 × 효력기간 단일 |
| 그룹의 의미 | 주문 가능 품목 목록 + 단가 | 할인율 |
| 주문 가능 품목 | 거래처 그룹의 품목 | 판매가 행이 있는 품목만 |

<div class="fm-scene">
  <p class="fm-scene-label">코드를 읽어야 나온 사실</p>
  <p>새 SaaS는 판매가 행이 없는 품목의 주문을 아예 막는다. 이건 테이블 정의가 아니라 <strong>주문 저장 로직</strong> 안에 있었다. 판매가 이관을 "단가 테이블을 옮긴다"로 끝냈다면 이관 직후 주문 화면에서 품목이 통째로 사라졌을 것이다.</p>
</div>

실제 가격 결정 규칙도 화면 코드가 아니라 DB 함수 본문에 숨어 있었다. 거래처 단가를 먼저 찾고 없으면 그룹 단가 그다음 품목 기본가를 쓰는 3단 폴백이었다. 에이전트에게 **함수와 프로시저와 뷰는 본문까지 읽으라**고 지시해 둔 덕에 나왔다.

### 멀쩡한 화면이 실은 죽어 있었다

출하 화면은 네 개가 멀쩡히 있었다. 코드도 있고 메뉴에도 있다. 에이전트가 상태값을 시점별로 나눠 세어 보니 어느 시점 이후 출하의 **99.8%가 첫 상태인 출하지시에서 멈춰** 있었다.

상차와 출고확정과 반품 화면은 사실상 아무도 쓰지 않았다. 화면 목록만 보고 분석했다면 쓰지 않는 화면 네 개를 새 SaaS에 새로 만들 뻔했다.

### 맥락을 모르는 검증자가 8건을 찾아냈다

매핑과 SQL을 쓴 에이전트에게 검증을 맡기면 통과한다. 자기가 세운 전제를 자기가 의심하지 않기 때문이다.

<div class="fm-scene">
  <p class="fm-scene-label">독립 검증 결과</p>
  <p>최근 주문의 거래처와 상품 조합 <strong>573개</strong>를 새 SaaS에 그대로 대입해 봤다. <strong>8개</strong>가 주문 불가로 나왔다. 사용 중지된 품목과 기존 시스템에서 예외적으로 주문이 들어온 매입 거래처가 섞여 있었다. 둘을 구분해서 전자는 정상으로 판정하고 후자는 전환 전 보정 항목으로 남겼다.</p>
</div>

검증 단계의 반박은 앞 단계 문서를 덮어쓰지 않고 **개정 이력**으로 남기게 했다. 1단계에서 "다른 영역 소관"이라며 제외했던 기능 하나가 검증에서 영향도 최상으로 올라간 일이 있었다.

```text
## 개정 이력
- 초판.
- 개정 (검증 단계 반박 반영): 출하 단가 자동기록 영향도 "—" → "상".
  출하 단가 자동기록이 판매가 유지의 주 경로임을 실측.
```

## 끝내 못 맡긴 것은 업무 판단이었다

에이전트가 아무리 코드를 잘 읽어도 답할 수 없는 질문이 있다. "이 기능을 계속 쓸 건가"처럼 사업 쪽에 답이 있는 질문이다.

이런 건 에이전트가 결정하지 않고 **질문 목록으로 모으게** 했다. 기준정보 영역에서만 12개가 나왔다. 질문마다 에이전트의 기본안과 영향 범위를 함께 적게 했으므로 나는 "기본안대로" 또는 "다르게"만 답하면 됐다.

가장 큰 결정은 고객사의 거래처들이 쓰는 주문앱이었다. 최근 주문의 대부분이 이 앱으로 들어오는데 새 SaaS에는 고객이 로그인하는 개념 자체가 없었다. 에이전트가 선택지를 정리해 올렸다.

1. 기존 서버를 앱 전용으로 남긴다
2. 새 SaaS에 고객 포털을 새로 만든다
3. 새 SaaS에 기존과 똑같은 API를 전용 모듈로 만든다

3번을 골랐다. 목표가 기존 서버를 내리는 것이므로 1번은 목표와 어긋나고 2번은 앱까지 다시 만들어야 한다. 3번은 경로와 요청과 응답과 결과 코드를 그대로 유지하므로 **앱은 접속 주소만 바꾸면 된다.** 이 결정 하나로 컷오버를 막고 있던 문제가 풀렸다.

## 지금까지의 결과

로컬 PostgreSQL에서 적재와 대사를 마쳤다. 업무 시나리오 실측과 운영 전환은 후속 작업으로 남았다.

| 확인 항목 | 로컬 리허설 결과 |
|---|---:|
| 보관 이력 7개 테이블 | 369,696행 · 테이블별 건수 일치 |
| 진행 중 주문 | 161건 · 상세 219행 |
| 진행 중 배송 배정 | 111건 · 상세 168행 |
| 확정에 필요한 판매가가 없는 주문 | 0건 |
| 배송 상세가 가리키는 주문 상세 누락 | 0건 |

같은 입력을 다시 넣으면 이미 적재한 행을 건너뛰게 했다. 변환 규칙을 고칠 때는 이관 표시와 ID 대응표로 해당 행만 찾아 지우고 다시 적재할 수 있다.

## 이 시리즈에서 다루는 것

<div class="fm-handoff">
  <a href="{{ '/posts/service-migration-gap-analysis/' | relative_url }}"><b>2편 · 갭 분석</b><span>테이블 이름이 아니라 업무 흐름으로 갭 찾기</span></a>
  <a href="{{ '/posts/service-migration-tenant-custom/' | relative_url }}"><b>3편 · 커스텀 설계</b><span>공통 코드를 건드리지 않는 테넌트 커스텀 등급</span></a>
  <a href="{{ '/posts/service-migration-data-mapping/' | relative_url }}"><b>4편 · 데이터 매핑</b><span>구조가 다른 데이터 모델 매핑과 리허설</span></a>
  <a href="{{ '/posts/service-migration-verification/' | relative_url }}"><b>5편 · 검증과 컷오버</b><span>앞 단계가 틀렸다고 가정하고 검증하기</span></a>
</div>

에이전트를 잘 쓴 비결 같은 건 없었다. **에이전트가 어디서 틀리는지 먼저 알아내고 그 자리마다 빈칸을 만들어 둔 것**이 전부다. 빈칸을 채우려면 근거를 찾아와야 하고 근거를 찾는 일은 에이전트가 사람보다 훨씬 잘한다.
