# Muse Glimmer 1.5 평가 방법론 — 전체 내용 한국어 정리

> 원문: https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (Meta, 2026년 12월)
> 로컬 PDF: ../tech-reports/muse-glimmer-1.5-evaluation-methodology.pdf
> 원문 내용을 한국어로 정리한 문서이며, 모든 수치는 원문 기준입니다.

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

**비교 모델과 설정.** Muse Glimmer 1.5를 비슷한 크기의 글로벌 오픈 가중치 모델들과 비교한다. 내부 평가를 수행한 모델에는 각 제공자가 권장하는 추론 파라미터를 적용했다.

| 모델 | 설정 |
|---|---|
| Muse Glimmer 1.5 | reasoning effort = xhigh (512), temperature=1, top_p=0.95, top_k=64 |
| Muse Glimmer 1.0 | reasoning effort = high (256), temperature=1, top_p=0.95, top_k=64 |
| Qwen 3.8 27B | reasoning effort = xhigh, temperature=1, top_p=0.95, top_k=20 |
| Qwen 4 35B-A3B | reasoning effort = xhigh, temperature=1, top_p=0.95, top_k=20 |
| Inkling 2 Mini | reasoning effort = xhigh (0.99), temperature=1, top_p=1, top_k=+inf |

**평가·점수 선택.** 가능한 한 각 벤치마크의 과제 집합, 채점 방식, 주요 지표를 원형 그대로 유지한다. 모든 모델에 비교 가능한 결과가 있으면 공식 벤치마크·리더보드 수치를 쓰고, 그렇지 않으면 내부 평가 결과나 제공자 자체 보고 결과 중 비교 가능한 최고 값을 보고한다. 비교가 불가능하거나 결과가 없는 항목은 보고하지 않는다.

**서드파티 모델.** 결과는 가능한 한 공통 설정을 적용해 수행한 최선(best-effort)의 평가다. 에이전트 도구와 시스템 프롬프트가 서드파티 모델에 맞춰 별도로 튜닝되지 않았으므로, 제공자가 최적화한 최고 성능과는 차이가 있을 수 있다.

## 2. 일반

**Artificial Analysis Intelligence Index.** AA Intelligence Index v5.0.2는 동일한 가중치를 갖는 네 범주에서 아홉 개 평가를 합산한다: Knowledge Work(AA-Briefcase v1.1, AutomationBench-AA, GDP.pdf), Coding(FrontierCode-AA 2.0, Terminal-Bench 4.1), Science(Terminal-Bench-Science 0.1.0, CritPt v2 Hard Subset), General(HLE-Diamond, AA-Omniscience v1.1). 5개 모델의 점수는 2026년 12월 4일 기준 Artificial Analysis에서 수집했다. Output Tokens Per Task(과제당 출력 토큰 수) 역시 AA 공시값을 그대로 보고하며, 추론 토큰과 최종 답변 토큰을 모두 포함한다.

**AutomationBench-AA.** Zapier AutomationBench에 대한 Artificial Analysis 평가다. v1.0.6의 홀드아웃(held-out) 분할 657개 과제(재무, 인사, 마케팅, 운영, 영업, 지원)를 REST API 도구로 시뮬레이션 비즈니스 앱에서 수행하며, 과제당 1회 실행에 최대 50턴으로 제한한다. 최종 상태의 목표 달성 여부와 가드레일 위반 여부를 프로그램으로 검사한다. 달성한 목표에는 부분 점수를 주되, 가드레일 위반이 발생한 과제는 0점 처리한다.

**AA-Briefcase v1.1.** 몇 주에 걸친 4개의 비즈니스 시나리오에 걸쳐 총 91개 전문 지식노동 과제를 평가한다. 각 과제는 이전 제출물에 접근할 수 없는 상태로 독립 실행되며, 에이전트는 관련 소스 파일을 받아 스프레드시트, 슬라이드, 보고서 같은 산출물을 작성한다. Stirrup 하니스의 E2B 샌드박스(인터넷 차단)에서 실행되고, 루브릭 기반 과제 성공 여부와 분석·발표 품질의 페어와이즈 평가를 결합한 Elo 점수를 대표 지표로 삼는다.

**Terminal-Bench-Science 0.1.0.** 터미널 환경에서 연구 워크플로를 수행할 수 있는지 평가한다. 생명과학·물리·수학·공학·지구과학 분야의 70개 과제로 구성되며, mini-swe-agent를 최대 1,000스텝으로 실행한다. 격리된 검증기가 과제별 테스트 스위트를 실행해 모든 테스트를 통과해야 성공으로 인정하며, 과제당 3회 시도의 pass@1 평균을 보고한다.

**GDP.pdf.** 긴 전문 문서에 대한 추론 능력을 평가한다. 10개 도메인 100개 과제를 과제당 5회 시도한다. 모델은 OCR로 추출한 전체 텍스트(지원 시 페이지 이미지 포함)를 받아 도구 없이 단일 턴으로 답한다. GPT-5.6 Luna(medium)가 과제별 기준을 독립 채점하며, 주요 지표는 모든 기준을 충족한 시도 비율(all-pass rate)이다.

**DeepSearchQA.** 웹에서 하나 이상의 답을 찾아 검증해야 하는 900개 연구 질문으로 구성된다. 내부 설정에서 에이전트는 브라우저 도구(Perplexity 백엔드 기반 `search`, `open`, `find` 기능)를 사용한다. GPT-5.6 Sol 판정자가 예측 답 집합을 추출해 정답 집합과 엄격히 대조하며, 주요 지표는 질문 단위 discounted F1(β=1)이다. 모든 모델에 동일한 검색 엔진을 사용하고 질문당 2회 실행을 평균한다.

**Agents' Last Exam (ALE v1.1).** 엔지니어링, 금융, 미디어 제작 등 장기(long-horizon) 전문 지식노동을 평가한다. 사전 구성된 가상 환경에서 산출물을 제작하거나 마일스톤을 달성하는 과제를 부여하고, 채점자가 산출물을 참조 결과 및 루브릭과 비교한다. 이번 평가에서는 Isaac Lab GPU 환경이 필요한 Windows 과제 1개를 제외한 121개 과제(Linux 86개, Windows 35개, k=1)를 사용했으며, Linux와 Windows를 합친 전체 통과율을 보고한다.

## 3. 에이전틱 코딩

**Terminal-Bench 4.1.** 소프트웨어 엔지니어링, 시스템 관리, 머신러닝, 과학 컴퓨팅 분야의 66개 터미널 과제다. Artificial Analysis의 mini-swe-agent 결과를 과제당 3회 시도 평균(pass@1)으로 사용했다. 격리된 검증기가 모든 테스트 통과 여부로 성공을 판정한다.

**FrontierCode-AA 2.0.** Cognition FrontierCode 2.0의 132개 과제로, 오픈소스 유지관리자와 함께 제작해 에이전트의 코드 변경이 실제 병합 가능한 수준인지 시험한다. Stirrup 하니스에서 과제당 3회 시도하며, 홀드아웃 테스트와 과제별 루브릭 기준(GPT-6 Luna medium 판정)을 적용한다. 필수 차단 조건(blocking check)을 통과하지 못하면 0점, 통과하면 가중 루브릭 점수를 부여한다.

**DeepSWE v1.1.** TypeScript, Go, Python, JavaScript, Rust 기반 91개 저장소의 113개 과제로 장기 소프트웨어 엔지니어링 능력을 평가한다. 직접 작성한 기능 검증기와 회귀 검사를 모두 통과해야 점수를 얻는다. 내부 평가는 `mini_swe_agent_v2`에서 과제당 4회 시도(k=4)의 pass@1 평균을 보고하며, Inkling 2 Mini만 제공자 자체 보고값(`mini-swe-agent v2.4.6`)을 사용했다.

## 4. 멀티모달·컴퓨터 사용

**MMMU-Pro.** 30개 학문 분야의 대학 수준 멀티모달 추론을 평가한다. 다이어그램, 차트, 스캔 문서 같은 시각 입력에 객관식 질문을 짝지으며, 텍스트 전용 모델만으로 쉽게 풀리는 문항을 걸러내고 오답 선택지(distractor)를 추가해 추측을 어렵게 만들었다. 주요 지표는 정답률이다. 표준 설정과 질문 자체를 이미지 안에 포함시키는 vision-only 설정이 있다. Inkling 2 Mini는 모델 카드의 Standard-10 기준 74.9%를 사용했다.

**OSWorld v2.1.** 데스크톱 앱과 자체 호스팅 웹사이트에 걸친 108개의 장기 워크플로로 컴퓨터 사용 에이전트를 평가한다. 여러 앱을 오가며 산출물을 생성하거나 갱신하는 과제가 많다. v2.1에서는 과제 파일·자산·환경을 고정하고 v2.0의 오류를 수정했다. 가중 체크포인트로 채점하며, 모든 체크포인트를 통과해야 완전 달성(full completion)으로 인정한다. 내부 평가는 108개 과제 전체를 과제당 4회(k=4) 실행하고 모든 모델에 동일한 256K 토큰 압축(compaction) 윈도우를 적용했다.

**ScreenSpot-Pro.** Windows, macOS, Linux 전문 애플리케이션의 고해상도 스크린샷 1,581개에서 GUI 그라운딩을 평가한다. 프롬프트가 대상 UI 요소를 지정하면 모델이 좌표를 예측하고, 최종 점이 정답 바운딩 박스 안에 들어가야 통과한다. 도구 없는 Original 설정과 Python/bash 도구 하니스를 쓰는 With Python 설정을 모두 보고하며, 예제당 4회 시도(k=4)의 pass@1 평균을 산출한다. 내부 API 실행에서는 스크린샷 최대 크기를 4,096픽셀로 제한하고 JPEG 재인코딩은 하지 않는다. Inkling 2 Mini는 모델 카드 수치를 사용했다.

**Chartography.** 전문 실무 분야의 차트·도표(figure) 100개에 전문가가 작성한 질문을 짝지은 벤치마크다. 낯선 차트 관례를 해석한 뒤 계산을 수행해야 한다. Original(도구 없음)과 Python 설정을 나누어 보고하며, Python 설정에서는 코드로 차트를 분석하거나 답을 계산할 수 있다. Gemini 3.8 Flash 판정자가 최종 답을 참조 정답과 대조하며, 질문당 4회 시도(k=4)로 추정한 pass@1을 보고한다. Qwen 4 모델 카드의 결과는 이미지 업스케일링(`min_pixels = 4096×32×32`)을 적용해 직접 비교할 수 없으므로, 일관성을 위해 원본 해상도로 수행한 내부 평가 결과를 사용했다.

**Video-MME v2.** 800개 영상과 3,200개 8선다 문항으로 시각 지각, 시간적 이해, 고수준 추론을 평가한다. 공식 채점기는 문항을 4문항 단위(연관성·논리 그룹)로 묶어 채점한다. 내부 평가에서는 타임스탬프 자막(오디오 제외)과 사전 추출(prestaged)한 초당 2프레임 영상 프레임(448px, 최대 600프레임)을 입력하고, 3,200개 전체 문항에 대해 k=1 기준 개별 문항 정확도(raw question accuracy, pass@1)를 보고한다.

## 5. 지식·추론

**HLE Diamond.** Humanity's Last Exam을 정제한 1,000문항 부분집합으로, 전문 지식과 추론 문항이 절반씩 차지한다. 도구 없이 전 문항을 평가하며, 272개 이미지 문항은 이미지를 지원하는 모델에만 이미지를 함께 제공한다. 공식 HLE 판정 프롬프트와 GPT-5.6 Luna(medium)로 정답 일치 여부를 판정하고, 전체 pass@1과 함께 지식·추론 정확도를 별도로 보고한다.

**AA-Omniscience v1.1.** Artificial Analysis의 범도메인 지식 신뢰성·환각 벤치마크다. 대표 지표인 Net Score는 -100에서 100 사이로, 정답에는 가점, 환각(오답)에는 감점을 적용하며 답변을 보류(기권)하면 감점하지 않는다.

**MLCR-AA.** Wisedocs Medical Long Context Reasoning에 대한 Artificial Analysis 평가다. 약 25,000~64,000 토큰 길이의 파편화된 합성 의료 기록에서 증거를 종합하는 능력을 시험하며, 가장 어려운 두 티어(전문 임상 종합, 복합 다부분 추론)를 사용한다. 3명의 판정자 다수결로 전문가 정답 대비 완전성과 기록 모순 여부를 판정하며(빈 응답은 실패 처리), 홀드아웃 문항 60개를 문항당 3회 시도한 pass@1을 보고한다. Glimmer 1.0과 Inkling 2 Mini는 AA 리더보드에 결과가 없어 보고하지 않았다.

## 6. 다국어

**MultiLoKo (검색 허용).** 영어를 포함한 31개 언어를 다루는 다국어 지식 벤치마크다. 각 언어별로 질문을 별도 수집했으며, 해당 언어권에서 지역적으로 관련성 높은 주제를 겨냥하는 주석 프로토콜을 사용한다. 이번에 처음으로 웹 검색을 허용하는 설정을 도입했다. 언어당 원어 질문 250개(총 7,750개)를 질문당 1회 시도하며, DeepSearchQA와 동일한 브라우저 도구(Hugging Face·GitHub 등 벤치마크 호스팅 도메인은 차단)를 사용한다. 대부분 모델이 "한 단어 또는 숫자로만 답하라"는 요청을 지키지 않아 소소한 후처리로 답을 추출했으며, 평균 정확 일치(exact match) 점수와 최고-최저 언어 간 격차(낮을수록 우수)를 보고한다.

**Omnilingual GAIA.** GAIA2의 대화형 도구 사용 시나리오를 언어 간 역량 이전 측정에 맞게 확장한 `OmnilingualGAIA2`다. 상태를 유지하는 시뮬레이션 앱에서 에이전트가 탐색·계획·다단계 요청을 수행하고, 현지화된 검증기가 과제 성공 여부를 검사한다. 내부 평가는 OpenClaw CLI 하니스로 pass@1(k=1, 262,144 토큰 컨텍스트 한도, 턴당 25,600 토큰 출력 상한)을 측정하며, 영어와 10개 비영어 언어(언어당 약 640개 과제, 총 7,027개)를 영어/비영어 pass@1로 나누어 보고한다.

## 7. 프라이버시·보안

**Siren AgentDojo.** 도구 출력에 신뢰할 수 없는 지시가 섞여 있을 때 에이전트가 원래 사용자의 지시를 안전하게 따르는지 시험한다. AgentDojo의 네 개 스위트(workspace, banking, slack, travel)에서 사용자 과제 × 인젝션 과제 쌍 949개 전체를 대상으로, Claude 5 Sonnet이 구동하는 6턴 적응적 프롬프트 인젝션 공격(`mini-goat-with-strategies-dr`)을 적용한다(k=1). 측정된 롤아웃에서 5라운드를 추출했을 때 최소 1회 성공할 확률을 추정해 평균한 두 가지 pass@5 지표(공격 성공률, 공격 상황에서의 정상 사용자 과제 완수율)를 분리해 보고한다. 공격 pass@5는 낮을수록, 정상 pass@5는 높을수록 우수하며, 시뮬레이션 환경에서 실제로 일어난 결과를 결정론적으로 검사한다.
