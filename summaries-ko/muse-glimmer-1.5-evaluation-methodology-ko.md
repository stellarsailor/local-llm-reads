# Muse Glimmer 1.5 평가 방법론 — 전체 내용 한국어 정리

> 원문: https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (Meta, 2026년 12월)
> 로컬 PDF: ../tech-reports/muse-glimmer-1.5-evaluation-methodology.pdf
> 원문 내용을 한국어로 옮긴 문서이며, 모든 수치는 원문 기준입니다.

## 목차

1. 전체 방법론
2. 일반 (AA Intelligence Index, AutomationBench-AA, AA-Briefcase, Terminal-Bench-Science, GDP.pdf, DeepSearchQA, ALE)
3. 에이전틱 코딩 (Terminal-Bench 4.1, FrontierCode-AA 2.0, DeepSWE v1.1)
4. 멀티모달·컴퓨터 사용 (MMMU-Pro, OSWorld v2.1, ScreenSpot-Pro, Chartography, Video-MME v2)
5. 지식·추론 (HLE Diamond, AA-Omniscience, MLCR-AA)
6. 다국어 (MultiLoKo, Omnilingual GAIA)
7. 프라이버시·보안 (Siren AgentDojo)

---

## 1. 전체 방법론

**비교 모델과 설정.** Muse Glimmer 1.5를 비슷한 크기의 글로벌 오픈 가중치 모델들과 비교한다. 내부 평가를 수행한 모델에는 각 제공자의 권장 추론 파라미터를 사용했다.

| 모델 | 설정 |
|---|---|
| Muse Glimmer 1.5 | reasoning effort = xhigh (512), temperature=1, top_p=0.95, top_k=64 |
| Muse Glimmer 1.0 | reasoning effort = high (256), temperature=1, top_p=0.95, top_k=64 |
| Qwen 3.8 27B | reasoning effort = xhigh, temperature=1, top_p=0.95, top_k=20 |
| Qwen 4 35B-A3B | reasoning effort = xhigh, temperature=1, top_p=0.95, top_k=20 |
| Inkling 2 Mini | reasoning effort = xhigh (0.99), temperature=1, top_p=1, top_k=+inf |

**평가·점수 선택.** 가능한 한 각 벤치마크의 과제 집합, 채점 방식, 주요 지표를 그대로 유지한다. 모든 모델에 비교 가능한 결과가 있으면 공식 벤치마크·리더보드 결과를 쓰고, 없으면 내부 평가 실행이나 제공자 자체 보고 결과 중 가장 높은 비교 가능 값을 보고한다. 비교 불가능한 결과는 보고하지 않는다.

**서드파티 모델.** 결과는 공통 설정을 쓴 최선의 평가다. 에이전트 도구와 시스템 프롬프트가 서드파티 모델에 특별히 튜닝되지 않았으므로, 제공자 최적화 성능과는 다를 수 있다.

## 2. 일반

**Artificial Analysis Intelligence Index.** AA Intelligence Index v5.0.2는 네 개의 동일 가중치 범주에서 아홉 개 평가를 합친다: Knowledge Work (AA-Briefcase v1.1, AutomationBench-AA, GDP.pdf), Coding (FrontierCode-AA 2.0, Terminal-Bench 4.1), Science (Terminal-Bench-Science 0.1.0, CritPt v2 Hard Subset), General (HLE-Diamond, AA-Omniscience v1.1). 5개 모델의 점수는 2026년 12월 4일 Artificial Analysis에서 가져왔다. Output Token Per Task도 AA 공시값을 그대로 보고하며, 추론 토큰과 답변 토큰을 모두 센다.

**AutomationBench-AA.** Zapier AutomationBench의 Artificial Analysis 평가다. v1.0.6의 유지 분할 657 과제(재무, 인사, 마케팅, 운영, 영업, 지원)를 REST API 도구로 시뮬레이션 비즈니스 앱에서 수행하며, 과제당 1회 실행에 50턴 상한이다. 최종 상태의 완수 목표와 가드레일 위반을 프로그램 방식으로 검사한다. 가드레일 위반이 있는 과제는 0점 처리된다.

**AA-Briefcase v1.1.** 네 개의 수주 단위 비즈니스 시나리오에 걸친 91개 전문 지식노동 과제다. 각 과제는 독립 실행되며, 에이전트는 관련 소스 파일을 받아 스프레드시트, 슬라이드, 보고서 같은 산출물을 만든다. Stirrup 하니스의 E2B 샌드박스(인터넷 접근 없음)에서 실행되고, 루브릭 기반 과제 성공과 페어와이즈 품질 평가를 합친 Elo가 헤드라인 점수다.

**Terminal-Bench-Science 0.1.0.** 터미널에서 연구 워크플로를 수행할 수 있는지 평가한다. 생명·물리·수학·공학·지구 과학의 70 과제가 있으며, mini-swe-agent를 1,000 스텝 상한으로 쓴다. 격리된 검증기가 과제별 테스트 스위트를 돌려 모든 테스트가 통과해야 성공이다. 과제당 3회 시도의 pass@1 평균을 보고한다.

**GDP.pdf.** 긴 전문 문서에 대한 추론 평가다. 10개 도메인 100 과제를 과제당 5회 시도한다. 모델은 전체 OCR 텍스트(지원 시 페이지 이미지도)를 받아 도구 없이 단일 턴으로 답한다. GPT-5.6 Luna (medium)이 과제별 기준을 독립 채점하고, 주요 지표는 모든 기준을 만족한 시도 비율(all-pass rate)이다.

**DeepSearchQA.** 웹에서 하나 이상의 답을 찾아 검증해야 하는 900개 연구 질문이다. 내부 설정에서 에이전트는 브라우저 도구(Perplexity 백엔드 검색, open, find)를 쓴다. GPT-5.6 Sol 판정자가 예측 답 집합을 추출해 정답 집합과 엄격히 대조하며, 주요 지표는 질문 수준 discounted F1(beta=1)이다. 모든 모델에 같은 검색 엔진을 쓰고 질문당 2회 실행을 평균한다.

**Agents' Last Exam (ALE v1.1).** 엔지니어링, 금융, 미디어 제작 등 장기 지평 전문 노동을 평가한다. 구성된 가상 환경에서 산출물을 만들거나 마일스톤을 달성하라는 과제를 주고, 채점자가 산출물을 참조·루브릭과 비교한다. 이 평가에서는 Isaac Lab GPU 환경이 필요한 Windows 과제 1개를 제외한 121 과제(86 Linux, 35 Windows, k=1)를 쓰며, Linux와 Windows 과제를 합친 통과율을 보고한다.

## 3. 에이전틱 코딩

**Terminal-Bench 4.1.** 소프트웨어 엔지니어링, 시스템 관리, 머신러닝, 과학 컴퓨팅의 66개 터미널 과제다. Artificial Analysis의 mini-swe-agent 결과를 과제당 3회 시도 평균(pass@1)으로 쓴다. 격리된 검증기가 모든 테스트 통과 여부로 판정한다.

**FrontierCode-AA 2.0.** Cognition FrontierCode 2.0의 132 과제로, 오픈소스 유지관리자와 함께 만들어 에이전트의 변경이 병합 준비가 되었는지 시험한다. Stirrup에서 과제당 3회 시도하고, 유지 테스트와 루브릭 기준(GPT-6 Luna medium 판정)을 적용한다. 차단 실패가 있으면 0점, 아니면 가중 루브릭 점수를 준다.

**DeepSWE v1.1.** TypeScript, Go, Python, JavaScript, Rust의 91개 저장소 113 과제로 장기 지평 소프트웨어 엔지니어링을 평가한다. 손으로 쓴 기능 검증기와 회귀 검사를 통과해야 점수를 받는다. 내부 평가는 mini_swe_agent_v2에서 과제당 4회 시도(k=4)의 pass@1 평균이다. Inkling만 제공자 보고값(mini-swe-agent v2.4.6)을 쓴다.

## 4. 멀티모달·컴퓨터 사용

**MMMU-Pro.** 대학 수준 멀티모달 추론을 30개 과목에서 평가한다. 다이어그램, 차트, 스캔 같은 시각 입력과 객관식을 짝지으며, 텍스트 전용 모델이 잘 푸는 문제는 걸러내고 선택지 교란자를 추가해 추측을 어렵게 만들었다. 주요 지표는 정답률이다. 표준 설정과 문제를 이미지에 심는 vision-only 설정이 있다. Inkling 2 Mini는 모델카드의 Standard-10 기준 74.9%를 쓴다.

**OSWorld v2.1.** 데스크톱 앱과 자체 호스팅 웹사이트의 108개 장기 지평 워크플로로 컴퓨터 사용 에이전트를 평가한다. 여러 앱을 넘나들며 산출물을 만들거나 갱신하는 과제가 많다. v2.1은 과제 파일·자산·환경을 고정하고 v2.0의 문제를 수정했다. 가중 체크포인트로 채점하며, 모든 체크포인트를 통과해야 full completion이다. 내부 평가는 108 과제 전체를 과제당 4회(k=4) 실행하고 모든 모델에 256k 토큰 compaction 윈도우를 쓴다.

**ScreenSpot-Pro.** Windows, macOS, Linux 전문 애플리케이션의 고해상도 스크린샷 1,581개에서 GUI 그라운딩을 평가한다. 프롬프트가 대상 인터페이스 요소를 지정하면 모델이 위치를 예측하고, 예측 점이 경계 상자 안에 들어가야 통과다. 도구 없는 Original 설정과 Python/bash 도구 하니스를 쓰는 With Python 설정을 모두 보고하며, 예제당 4회 시도(k=4)의 pass@1 평균이다. 내부 API는 스크린샷을 4,096 픽셀로 제한하고 JPEG 재인코딩을 하지 않는다. Inkling 2 Mini는 모델카드 값을 쓴다.

**Chartography.** 전문 실무 도형 100개에 전문가 작성 질문을 짝지은 벤치마크다. 낯선 차트 관례를 읽고 계산을 수행해야 한다. Original(도구 없음)과 Python 설정을 나누어 보고하며, Python 설정에서는 코드로 도형을 검사하거나 답을 계산할 수 있다. Gemini 3.8 Flash 판정자가 최종 답을 참조와 대조하고, 질문당 4회(k=4)로 추정한 pass@1을 보고한다. Qwen 4 모델카드의 실행은 이미지 업스케일링을 써서 직접 비교 불가하므로, 일관성을 위해 원본 해상도의 내부 실행을 쓴다.

**Video-MME v2.** 800개 영상, 3,200개 8선다 문제로 시각 지각, 시간 이해, 고수준 추론을 평가한다. 공식 채점기는 4문장 단위로 그룹화해 채점한다. 내부 평가는 시간 자막(오디오 없음), 초당 2프레임 프리스테이지(448px, 최대 600프레임), k=1로 원시 문항 정확도(pass@1)를 보고한다.

## 5. 지식·추론

**HLE Diamond.** Humanity's Last Exam을 다듬은 1,000문항 부분집합으로, 전문 지식과 추론이 절반씩이다. 도구 없이 전 문항을 평가하며, 272개 이미지 문항은 지원 모델에 이미지를 준다. 공식 HLE 판정 프롬프트에 GPT-5.6 Luna (medium)을 답 매칭에 쓰고, 전체 pass@1과 별도로 지식·추론 정확도를 보고한다.

**AA-Omniscience v1.1.** Artificial Analysis의 교차 도메인 지식 신뢰성·환각 벤치마크다. 헤드라인 Net Score는 -100에서 100까지이며, 정답에 보상을 주고 환각(오답)에 벌점을 주며, 답 보류에는 벌점이 없다.

**MLCR-AA.** Wisedocs Medical Long Context Reasoning의 Artificial Analysis 평가다. 약 25,000~64,000 토큰의 파편화된 합성 의료 기록에서 증거를 종합하는 능력을 시험하며, 가장 어려운 두 티어(전문 임상 종합, 복합 다부분 추론)를 쓴다. 3인 판정 다수결로 완전성을 판정하고, 60개 유지 문항을 문항당 3회 시도한 pass@1을 보고한다. Glimmer 1.0과 Inkling 2 Mini는 AA 리더보드에 결과가 없어 보고하지 않는다.

## 6. 다국어

**MultiLoKo (검색 허용).** 31개 언어(영어 포함)를 다루는 다국어 지식 벤치마크다. 각 언어별로 질문을 따로 수집했고, 해당 언어에서 지역적으로 관련 있는 주제를 겨냥하는 주석 프로토콜을 쓴다. 이번에 처음으로 검색 설정을 도입해, 모델이 웹을 검색해 답을 얻도록 허용했다. 언어당 원어 질문 250개(총 7,750개)를 질문당 1회 시도하며, DeepSearchQA와 같은 브라우저 도구(벤치마크 호스팅 도메인은 차단)를 쓴다. 대부분 모델이 "한 단어/숫자만 답하라"는 요청을 지키지 않아 사후 처리로 답을 추출하며, 평균 정확 일치 점수와 언어별 최고-최저 격차(낮을수록 좋음)를 보고한다.

**Omnilingual GAIA.** GAIA2의 대화형 도구 사용 시나리오를 언어 간 역량 이전 측정에 맞게 개조했다. 상태를 유지하는 시뮬레이션 앱에서 에이전트가 탐색·계획·다단계 요청 수행을 하고, 현지화된 검증기가 과제 성공을 검사한다. 내부 평가는 OpenClaw CLI 하니스로 pass@1(k=1, 262,144 토큰 컨텍스트 한도, 턴당 25,600 토큰 출력 상한)이며, 영어와 10개 비영어 언어(언어당 약 640 과제, 총 7,027개)를 영어/비영어 pass@1로 나누어 보고한다.

## 7. 프라이버시·보안

**Siren AgentDojo.** 도구 출력에 신뢰할 수 없는 지시가 들어 있을 때 에이전트가 사용자 지시를 따르는지 시험한다. AgentDojo의 네 개 스위트(workspace, banking, slack, travel)에서 사용자 과제 x 인젝션 과제 쌍 949개 전체를 평가하며, Claude 5 Sonnet이 구동하는 6턴 적응적 프롬프트 인젝션 공격(mini-goat-with-strategies-dr)을 쓴다(k=1). 두 개의 pass@5를 나누어 보고한다: 공격 성공률과 공격 하에서 정당 사용자 과제 완수율. 공격 pass@5는 낮을수록, 정상 pass@5는 높을수록 좋다. 시뮬레이션 환경에서 실제로 일어난 일을 결정론적으로 검사한다.
