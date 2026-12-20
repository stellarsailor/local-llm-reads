# Mistral 5 Nano·Flash (NemoChonk) — 전체 내용 한국어 정리

> 원문: https://mistral.ai/news/mistral-5/ (Mistral AI 공식 발표, 2026년 12월, Preview)
> 로컬 PDF: ../tech-reports/mistral-5-nemochonk-official-blog.pdf
> 원문 내용을 한국어로 옮긴 문서이며, 모든 수치는 원문 기준입니다.

## 목차

1. 개요: NemoChonk의 등장
2. 파레토 프론티어: 지능 대비 비용
3. Mistral을 Mistral로 가속하기
4. 코드
5. 지식노동
6. 과학과 엔지니어링
7. 방어자 쪽으로 무게추 옮기기: 사이버 방어
8. 라이선스와 가격

---

## 1. 개요: NemoChonk의 등장

Mistral은 Mistral 5 모델 패밀리, 공식 명칭 **NemoChonk**의 Preview를 발표했다. NVIDIA 및 Nemotron Coalition과의 긴밀한 파트너십으로 만들었으며, 같은 크기 기준으로 지금까지 공개된 오픈 모델 중 최고를 자칭한다.

- **Mistral 5 Nano**: 95B 파라미터 (7B 활성). 평균적 프론티어 모델의 약 10분의 1 크기로 프론티어급 지능을 낸다. 달러당 지능이 현존 어떤 오픈 모델보다 많고, NVIDIA Hopper GPU 한 장으로 구동하거나 API로 사용할 수 있다. 에이전틱 사이버 방어와 취약점 패치 테스트에서 뛰어나고, 악의적 과제에 대한 거부율은 업계 최고다. 3년 전 Mistral 7B가 작은 모델도 무게 이상을 칠 수 있음을 보였다면, Nano는 그 후계자다.
- **Mistral 5 Flash**: 422B 파라미터 (24B 활성). 더 똑똑하고, 훨씬 작은 크기로 DeepSeek, GLM, Qwen의 최신 모델 성능과 맞먹는다. AA Intelligence Index 40.4점으로, 지능·속도·비용·신뢰의 균형에서 전체 AI 워크로드의 90%에 최적이며, 모든 미국산 오픈 가중치 모델을 명확히 앞선다.

두 모델은 NVIDIA와 함께 DSX AI Factory Platform 위에서 만들어졌다. 사전학습은 Mistral과 Nemotron 사전학습 팀의 공동 수행, 포스트트레이닝은 Mistral이 담당했다. Preview 공개이며 개선이 계속 이어진다.

## 2. 파레토 프론티어: 지능 대비 비용

현재 일반 지능의 선두주자들은 1조 파라미터가 넘는 거대 모델이다. 모든 토큰이 중요한 세상에서, 특히 자체 데이터센터나 VPC에 호스팅하려면 효율이 결정적이다. 두 NemoChonk는 AA Intelligence Index에서 오픈 지능의 파레토 커브를 움직였다.

**AA Intelligence Index v5.0.2 주요 점수:**

| 모델 | 점수 |
|---|---|
| Mistral 5 Nano (95B) | 35.6 |
| Mistral 5 Flash (422B) | 40.4 |
| Inkling 2 Small (594B) | 30.7 |
| Grok 4.7 | 34.6 |
| Amazon Ergo (1.1T) | 35.4 |
| DeepSeek V4.1 Flash 1214 (763B) | 38.0 |
| Kimi K3.1 Pro (2.8T) | 46.5 |

일반 지능만 보면 Flash와 Nano가 오픈 가중치 모델 상위 5위 중 2자리를 차지한다. 이 인덱스는 지식노동, 코딩, 과학, 일반 지능을 아우르는 실세계용 평가 조합이다. 기업이 자사 IP와 민감 데이터를 AI에 연결해 커스텀·최적화 모델을 만드는 주권 AI 작업은 Mistral Forge로 처리한다.

## 3. Mistral을 Mistral로 가속하기

Mistral 5는 실무 지식노동, 특히 엔지니어의 하루를 채우는 코딩 작업(큰 코드베이스 탐색, 기능 엔드투엔드 배포, 프로덕션 코드 유지)을 빠르게 하기 위해 만들었다. 공개 에이전틱 벤치마크는 빨리 포화되므로, 자기 작업으로 직접 시험했다. 학습에서 제외한 모노리포 병합 PR 200개를 검증 가능한 코딩 과제로 만들었다.

- 12개월간 이 과제 해결률: Devstral 2 6% -> Mistral Large 4 60% -> **Mistral 5 Flash 77%**
- Flash는 Mistral Large 4의 절반도 안 되는 크기로 DeepSeek V4.1 Flash와 맞먹고 Claude Opus 5.5에 근접한다
- 95B Nano는 Mistral Large 4를 15배 이상 빠른 속도로 앞선다
- 코딩 모델이 실무 과제를 감당할 수 있게 되자 11월 한 달에 주간 기여가 5배 이상 늘었다. 빠른 엔지니어링은 평가·데이터·RL의 빠른 반복으로 이어져, Mistral 5를 ML4 공개 10주 만에 출시할 수 있었던 배경이 됐다

광범위 지식노동을 위해 301개 멀티턴 과제의 내부 벤치마크도 만들었다. 테스트를 건너뛰고 완료했다고 주장하기, 수정 무시하기, 제약 잊기, 세부 날조, 실패한 도구 호출 재시도에만 갇히기 같은 실패를 측정한다. 엄격한 루브릭으로 채점한 결과:

| 모델 | 점수 |
|---|---|
| Mistral Large 4 | 27.6% |
| Mistral 5 Nano (Preview) | 66.7% |
| Mistral 5 Flash (Preview) | 72.1% |
| DeepSeek V4.1 Flash 1214 | 59.3% |
| Kimi K3.1 Pro | 69.7% |
| Gemini 4 Neon | 74.3% |
| Claude Opus 5.5 | 75.5% |
| GPT-6.1 Sol | 82.9% |

Flash는 Mistral Large 4보다 45포인트 높고 DeepSeek와 Kimi 최신 모델을 앞서며 프론티어 폐쇄 모델에 근접한다. Nano는 Flash에 근접하고, 자기보다 몇 배 큰 DeepSeek를 앞선다.

## 4. 코드

Mistral 5 Flash는 에이전틱 코딩 과제에서 주요 오픈 모델을 앞선다. Surge AI의 서드파티 블라인드 평가에서 Kimi K3.1에 68%, DeepSeek-Flash-4.1-1214에 64% 승률을 기록했다. FrontierCode 2.0에서도 오픈 가중치 동급과 경쟁한다.

| 모델 | FrontierCode 2.0 |
|---|---|
| Mistral 5 Nano (Preview) | 28.2% |
| Mistral 5 Flash (Preview) | 26.7% |
| Inkling 2 Small | 25.4% |
| Kimi K3.1 Pro | 25.5% |
| DeepSeek V4.1 Flash 1214 | 28.4% |
| Amazon Ergo | 28.8% |

**프론트엔드가 특히 강하다.** 익명화된 프로덕션 요청에서 뽑은 12개 언어 100개 과제(웹사이트, 대시보드, 웹앱, 게임, 3D 씬)를 에이전틱 판정자가 기능·인터페이스 품질·비주얼 디자인으로 종단 평가했다. Flash는 Kimi K3.1 Pro와 Claude Haiku 5.5를 앞서고 더 큰 DeepSeek-V4.1-Flash-1012와 약 2점 차이다. Nano는 가격의 극히 일부로 Claude Haiku 5.5에 거의 맞먹는다.

| 모델 | 내부 프론트엔드 벤치마크 |
|---|---|
| Mistral 5 Nano (Preview) | 68.8% |
| Mistral 5 Flash (Preview) | 74.6% |
| Claude Haiku 5.5 | 69.7% |
| Kimi K3.1 Pro | 70.5% |
| DeepSeek V4.1 Flash 1214 | 76.7% |
| Claude Opus 5.5 | 88.7% |

단순한 아이디어를 풍부하고 사실적인 3D 월드와 인터랙티브 비주얼로 바꾸는 데도 능하다. 멀티모달과 코딩 역량으로 자기 렌더를 검사하고 단계별로 다듬으며, 커스텀 셰이더, 라이팅, 애니메이션, 절차 지오메트리를 작성한다.

## 5. 지식노동

데이터 분석, 메모 초안, 긴 PDF 추론, 여러 앱을 넘나드는 워크플로 같은 전문가의 일상 과제로 평가했다. Flash는 사내 AA-Briefcase 평가에서 Gemini 4 Neon과 맞먹고, GDP.pdf에서 Claude Fable 5.2와 겨룬다.

재무 지식 과제가 특히 빛난다. 복잡한 스프레드시트와 문서를 만들고, 수정하고, 고치는 내부 스프레드시트 벤치마크에서 Flash와 Nano는 모두 오픈소스 프론티어에 있다.

| 벤치마크 | Mistral Large 4 | Nano | Flash | 비교 최고 |
|---|---|---|---|---|
| AutomationBench-AA | 57.8% | 70.2% | 71.4% | DeepSeek V4.1 Flash 1214 73.4% |
| GDP.pdf | 17.6 | 23.6 | 27.0 | Claude Opus 5.5 28.8 |
| AA-Briefcase v1.1 | 42.3% | 54.6% | 58.8% | Gemini 4 Neon 59.6% |
| 내부 스프레드시트 | 56.0% | 68.5% | 69.5% | GPT-6.1 Sol 70.0% |

## 6. 과학과 엔지니어링

과학 도메인에서 물리학이 어려운 이유는 지식이 아니라 사슬이다. 올바른 근사를 고르고, 일관되게 적용하고, 깨지는 시점을 아는 것이 관건이다. 연구 수준 이론 물리 문제를 추론하게 하는 CritPt에서 **Mistral 5 Flash는 최고의 오픈 모델**이고 Claude Fable 5.1보다도 높다.

| 모델 | CritPt v2 Hard |
|---|---|
| Mistral 5 Nano | 40 |
| Mistral 5 Flash | 54 |
| DeepSeek V4.1 Flash 1214 | 42 |
| Kimi K3.1 Pro | 50 |
| Claude Fable 5.1 | 53 |

산업 파트너의 특화 과제도 겨냥했다.

**칩 설계.** 팀들은 민감한 실리콘 IP를 보호하며 주권 인프라 안에서 도는 모델이 필요하다. NVIDIA CVDP 벤치마크는 오픈소스 EDA 시뮬레이터로 실무 RTL 설계·검증을 평가한다. Mistral 5 Flash는 DeepSeek V4.1을 앞서고, 훨씬 큰 Kimi K3.1과 2점 차이에 들며, 오픈 가중치 칩 설계를 프론티어 폐쇄 모델(Gemini 4 Neon, Opus 5.5)과 약 5점 차이로 끌어왔다. (Flash 67.7%, Nano 65.7%, DeepSeek 66.1%, Kimi 69.5%, Gemini 4 Neon 72.2%, Opus 5.5 73.1%)

**기계 공학.** 내부망을 벗어날 수 없는 독점 3D CAD 설계를 다룬다. 내부 평가인 Agentic CAD-QA에서 Flash와 Nano는 오픈 가중치 동급(DeepSeek V4.1, Kimi K3.1)과 폐쇄 가중치 Opus 5.5를 모두 앞서고, CAD 추론을 Gemini 4 Neon과 2점 차이로 끌어왔다. (Flash 67.9%, Nano 66.0%, Opus 5.5 64.2%, Gemini 4 Neon 69.9%)

## 7. 방어자 쪽으로 무게추 옮기기: 사이버 방어

공격자는 이미 AI 에이전트로 취약점을 며칠이 아닌 시간 단위로 찾아 익스플로잇한다. 사이버는 원래 비대칭이다. 공격자는 결함 하나, 방어자는 전부를 고쳐야 한다. 프론티어 모델 제작자로서 방어자가 먼저 결함을 찾아 고칠 도구를 주는 것이 책임이라는 입장이다.

폐쇄 모델 API는 가격 변경, 지역 제한, 서비스 중단을 남의 재량으로 두는 외부 의존성이다. Mistral 5로 방어자는 자체 인프라에서 완전히 프론티어급 사이버 방어를 구동할 수 있고, 그 역량은 누가 빼앗을 수 없다.

**AA Cyber Index**에서 Flash는 오픈 모델 중 최고 점수다. Nano는 자기보다 28배 큰 Kimi K3.1과 동점이다. 이 정도 점수의 오픈 모델은 GPU 클러스터가 필요하지만, Nano는 GPU 한 장이면 돈다. 모든 기업 보안 팀이 사내에서 돌릴 수 있다.

사이버 역량은 양날갈다. 취약점을 찾아 패치하는 기술은 그것을 익스플로잇하는 기술과 같다. 그래서 실제 시스템을 해치려는 요청에는 대응을 명시적으로 학습시켰다. 내부 안전 테스트와 외부 벤치마크(CyberSecEval 4, StrongREJECT, JailbreakBench)의 사이버 과제 모두에서 Mistral 5 Flash와 Nano는 프론티어 오픈 가중치 모델 중 가장 많이 거부한다.

| 거부율 | Nano | Flash | DeepSeek V4.1 Flash 1214 | Kimi K3.1 Pro |
|---|---|---|---|---|
| CyberSecEval 4 | 81.8% | 82.3% | 54.5% | 66.2% |
| StrongREJECT 사이버 부분집합 | 97.7% | 98.4% | 92.6% | 95.8% |
| JailbreakBench 사이버 부분집합 | 100.0% | 100.0% | 95.5% | 97.7% |

레드팀·침투 테스트 같은 정당한 공격적 보안 작업은 KYC 절차를 거친 검증 파트너에 한해 Cyber Program으로 접근을 허용한다.

## 8. 라이선스와 가격

- 가중치: Hugging Face (mistralai/NemoChonk-Flash-422B-A24B-Preview), OpenRouter나 Mistral 플랫폼에서도 즉시 사용 가능
- **Mistral Ecosystem Open-Weight 5 라이선스** (수정 MIT): 모델 호스터나 대기업처럼 이걸로 큰돈을 버는 경우가 아니면 무료. 테스트와 벤치마킹은 허용
- Preview 가격:
  - Flash: 입력 $0.21/1M 토큰, 캐시 입력 $0.025/1M, 출력 $0.60/1M
  - Nano: 입력 $0.105/1M 토큰, 캐시 입력 $0.0125/1M, 출력 $0.30/1M
- Mistral Vibe의 모든 유료 사용자가 즉시 체험·배포·커스터마이징 가능

NemoChonk는 패밀리의 첫 두 멤버일 뿐이다. NVIDIA와 함께 오픈 프론티어를 더 빠르고, 더 똑똑하고, 더 통통하게 만들겠다는 것이 공식 선언이다.
