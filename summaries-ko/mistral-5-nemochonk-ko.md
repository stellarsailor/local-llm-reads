# Mistral 5 Nano·Flash (NemoChonk) — 전체 내용 한국어 정리

> 원문: https://mistral.ai/news/mistral-5/ (Mistral AI 공식 발표, 2026년 12월, Preview)
> 로컬 PDF: ../tech-reports/mistral-5-nemochonk-official-blog.pdf
> 원문 내용을 한국어로 정리한 문서이며, 모든 수치는 원문 기준입니다.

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

Mistral이 Mistral 5 모델 패밀리, 공식 명칭 **NemoChonk**의 Preview를 발표했다. NVIDIA 및 Nemotron Coalition과의 긴밀한 파트너십으로 개발했으며, 체급(파라미터 크기) 대비 역대 최고의 오픈 모델임을 내세운다.

- **Mistral 5 Nano**: 총 95B 파라미터(7B 활성). 평균적인 프론티어 모델의 약 10분의 1 크기로 프론티어급 지능을 발휘한다. 달러당 지능(비용 대비 성능)이 현존 어떤 오픈 모델보다 높으며, NVIDIA Hopper GPU 한 장으로 직접 구동하거나 API로 이용할 수 있다. 에이전틱 사이버 방어와 취약점 패치 테스트에서 탁월한 성적을 거뒀고, 악의적 요청에 대한 거부율은 업계 최고 수준이다. 3년 전 Mistral 7B가 작은 모델도 체급 이상의 성능을 낼 수 있음을 증명했다면, Nano는 그 당당한 후계자다.
- **Mistral 5 Flash**: 총 422B 파라미터(24B 활성). 한층 더 똑똑하며, 훨씬 작은 크기로 DeepSeek·GLM·Qwen의 최신 모델과 대등한 성능을 낸다. AA Intelligence Index 40.4점을 기록해 지능·속도·비용·신뢰의 균형 면에서 전체 AI 워크로드의 90%에 최적이며, 훨씬 작은 크기로 모든 미국산 오픈 가중치 모델을 명확히 앞선다.

두 모델은 NVIDIA와 함께 DSX AI Factory Platform 위에서 개발했다. 사전학습은 Mistral과 Nemotron 사전학습 팀이 공동으로 수행했고, 포스트트레이닝은 Mistral이 담당했다. 이번 공개는 Preview 버전이며 지속적인 개선이 이어질 예정이다.

## 2. 파레토 프론티어: 지능 대비 비용

현재 일반 지능의 선두주자들은 1조 파라미터를 훌쩍 넘는 초대형 모델이다. 모든 토큰이 비용으로 직결되는 환경, 특히 자체 데이터센터나 VPC에 직접 호스팅하려는 경우에는 효율이 결정적이다. 두 NemoChonk 모델은 AA Intelligence Index에서 오픈 모델의 지능-비용 파레토 곡선을 한 단계 끌어올렸다.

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

일반 지능만 놓고 봐도 Flash와 Nano가 오픈 가중치 모델 상위 5위 중 두 자리를 차지한다. 이 지수는 지식노동, 코딩, 과학, 일반 지능을 아우르는 실무 중심의 종합 평가다. 기업이 자사 IP와 민감한 데이터를 AI에 연결해 맞춤형·최적화 모델을 구축하는 주권 AI(Sovereign AI) 수요는 Mistral Forge로 지원한다.

## 3. Mistral을 Mistral로 가속하기

Mistral 5는 실무 지식노동, 특히 엔지니어의 하루를 채우는 코딩 작업(대규모 코드베이스 탐색, 기능의 종단간 배포, 프로덕션 코드 유지보수)을 가속하기 위해 만들었다. 공개 에이전틱 벤치마크는 빠르게 포화되고 실무의 일부만 포착하므로, 자사 업무로 직접 시험했다. 학습 데이터에서 제외한 모노리포의 병합된 PR 200개를 검증 가능한 코딩 과제로 변환해 오염 없는 실무 평가를 구축했다.

- 최근 12개월간 이 과제 해결률: Devstral 2 **6%** → Mistral Large 4 **60%** → **Mistral 5 Flash 77%**
- Flash는 Mistral Large 4의 절반도 안 되는 크기로 DeepSeek V4.1 Flash와 맞먹고 Claude Opus 5.5에 근접한다.
- 95B Nano는 Mistral Large 4보다 **15배 이상 빠른 속도**로 실행되면서 성능도 앞선다.
- 코딩 모델이 모노리포의 실무 과제를 감당할 수준에 이르자 11월 한 달간 주간 기여도가 5배 이상 늘었다. 엔지니어링 속도가 빨라지면서 평가·데이터·RL의 반복 주기도 단축되었고, 이것이 Mistral Large 4(ML4) 공개 후 불과 10주 만에 Mistral 5를 출시할 수 있었던 배경이 됐다.

더 폭넓은 지식노동 역량을 검증하기 위해 301개 멀티턴 과제로 구성된 내부 벤치마크도 만들었다. 테스트를 건너뛰고 실행했다고 주장하거나, 수정 요청을 무시하고, 제약 조건을 잊거나, 없는 내용을 지어내고, 실패한 도구 호출을 무한 재시도하는 등 실무에서 흔한 실패 양상을 측정한다. 엄격한 루브릭으로 채점한 결과는 다음과 같다.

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

Flash는 Mistral Large 4보다 45%p 높고 DeepSeek와 Kimi의 최신 모델을 앞서며 프론티어 독점 모델에 근접한다. Nano 역시 Flash에 근접한 성적을 내며, 훨씬 작은 크기로 DeepSeek를 앞선다.

## 4. 코드

Mistral 5 Flash는 에이전틱 코딩 과제에서 주요 오픈 모델을 앞선다. Surge AI가 수행한 서드파티 블라인드 평가에서 Kimi K3.1 대비 68%, DeepSeek-Flash-4.1-1214 대비 64%의 승률을 기록했다. FrontierCode 2.0에서도 동급 오픈 가중치 모델들과 대등하게 경쟁한다.

| 모델 | FrontierCode 2.0 |
|---|---|
| Mistral 5 Nano (Preview) | 28.2% |
| Mistral 5 Flash (Preview) | 26.7% |
| Inkling 2 Small | 25.4% |
| Kimi K3.1 Pro | 25.5% |
| DeepSeek V4.1 Flash 1214 | 28.4% |
| Amazon Ergo | 28.8% |

**프론트엔드 구현에 특히 강하다.** 익명화된 프로덕션 요청에서 추출한 12개 언어 100개 과제(웹사이트, 대시보드, 웹앱, 게임, 3D 씬)를 대상으로, 에이전틱 판정자가 기능·인터페이스 품질·시각 디자인 전반을 종단간(end-to-end) 평가했다. Flash는 Kimi K3.1 Pro와 Claude Haiku 5.5를 앞서고 더 큰 DeepSeek-V4.1-Flash-1012와 약 2점 차이다. Nano는 훨씬 저렴한 비용으로 Claude Haiku 5.5에 거의 맞먹는 성능을 낸다.

| 모델 | 내부 프론트엔드 벤치마크 |
|---|---|
| Mistral 5 Nano (Preview) | 68.8% |
| Mistral 5 Flash (Preview) | 74.6% |
| Claude Haiku 5.5 | 69.7% |
| Kimi K3.1 Pro | 70.5% |
| DeepSeek V4.1 Flash 1214 | 76.7% |
| Claude Opus 5.5 | 88.7% |

단순한 아이디어를 풍부하고 사실적인 3D 월드와 인터랙티브 비주얼로 구현하는 데도 능하다. 뛰어난 멀티모달·코딩 역량을 바탕으로 자신이 만든 렌더 결과를 직접 검사하며 단계별로 다듬고, 커스텀 셰이더, 라이팅, 애니메이션, 절차적 지오메트리(procedural geometry)를 작성한다.

## 5. 지식노동

데이터 분석, 메모 초안 작성, 긴 PDF 추론, 여러 앱을 넘나드는 워크플로 등 전문가가 일상적으로 처리하는 과제로 평가했다. Flash는 비공개 AA-Briefcase 평가에서 Gemini 4 Neon과 맞먹고, GDP.pdf에서 Claude Fable 5.2와 겨룬다.

특히 재무 분야 지식노동 과제에서 두각을 나타낸다. 복잡한 스프레드시트와 문서를 생성·편집·수정하는 내부 스프레드시트 벤치마크에서 Flash와 Nano 모두 오픈소스 최상위권(프론티어)에 자리하며, Kimi K3.1과 대등한 성능으로 GPT-6.1 Sol을 바짝 뒤쫓는다.

| 벤치마크 | Mistral Large 4 | Nano | Flash | 비교 최고 |
|---|---|---|---|---|
| AutomationBench-AA | 57.8% | 70.2% | 71.4% | DeepSeek V4.1 Flash 1214 73.4% |
| GDP.pdf | 17.6 | 23.6 | 27.0 | Claude Opus 5.5 28.8 |
| AA-Briefcase v1.1 | 42.3% | 54.6% | 58.8% | Gemini 4 Neon 59.6% |
| 내부 스프레드시트 | 56.0% | 68.5% | 69.5% | GPT-6.1 Sol 70.0% |

## 6. 과학과 엔지니어링

과학 분야 중에서도 물리학이 모델에게 어려운 이유는 지식의 양이 아니라 **추론의 연쇄 과정(chain)** 때문이다. 적절한 근사법을 선택하고, 일관되게 적용하며, 그 근사가 깨지는 지점을 정확히 파악해야 한다. 연구 수준의 이론 물리 문제를 추론하는 CritPt에서 **Mistral 5 Flash는 최고의 오픈 모델**이며 Claude Fable 5.1보다도 높은 점수를 기록했다.

| 모델 | CritPt v2 Hard |
|---|---|
| Mistral 5 Nano | 40 |
| Mistral 5 Flash | 54 |
| DeepSeek V4.1 Flash 1214 | 42 |
| Kimi K3.1 Pro | 50 |
| Claude Fable 5.1 | 53 |

산업 파트너들의 특수한 실무 과제도 염두에 두고 설계했다.

**칩 설계.** 반도체 팀은 민감한 실리콘 IP를 보호해야 하므로 주권 인프라 내부에서 실행할 수 있는 모델이 필요하다. 오픈소스 EDA 시뮬레이터로 실무 RTL 설계·검증을 평가하는 NVIDIA CVDP 벤치마크에서 Mistral 5 Flash는 DeepSeek V4.1을 앞서고, 훨씬 큰 Kimi K3.1과 2점 이내 격차를 기록했으며, 오픈 가중치 모델의 칩 설계 성능을 프론티어 독점 모델(Gemini 4 Neon, Claude Opus 5.5)과 약 5점 차이까지 좁혔다(Flash 67.7%, Nano 65.7%, DeepSeek 66.1%, Kimi 69.5%, Gemini 4 Neon 72.2%, Opus 5.5 73.1%).

**기계 공학.** 사내망을 벗어날 수 없는 독점 3D CAD 설계를 다룬다. 에이전틱 CAD 검사와 기하학적 추론을 평가하는 내부 벤치마크 Agentic CAD-QA에서 Flash와 Nano는 동급 오픈 가중치 모델(DeepSeek V4.1, Kimi K3.1)은 물론 독점 모델인 Opus 5.5까지 모두 앞서고, 오픈 가중치 CAD 추론을 Gemini 4 Neon과 2점 차이까지 끌어올렸다(Flash 67.9%, Nano 66.0%, Opus 5.5 64.2%, Gemini 4 Neon 69.9%).

## 7. 방어자 쪽으로 무게추 옮기기: 사이버 방어

공격자들은 이미 AI 에이전트를 활용해 취약점을 며칠이 아니라 몇 시간 만에 찾아내 악용(익스플로잇)하고 있다. 사이버 보안은 본래 비대칭적이다. 공격자는 결함 하나만 찾으면 되지만, 방어자는 모든 결함을 막아야 한다. 프론티어 모델 개발사로서 방어자가 먼저 결함을 찾아 고칠 수 있는 도구를 제공하는 것이 책임이라는 것이 Mistral의 입장이다.

사이버 방어는 타인의 약관에 의존할 수 없다. 독점 모델 API를 쓰면 가격 인상, 지역 제한, 예고 없는 서비스 중단 같은 위험을 외부 제공자의 재량에 맡기게 된다. Mistral 5를 이용하면 방어자가 자체 인프라에서 온전히 프론티어급 사이버 방어 역량을 구동할 수 있고, 외부 사정으로 역량이 중단될 우려가 없다.

**AA Cyber Index**에서 Flash는 오픈 모델 중 최고 점수를 기록했고, Nano는 자기보다 28배 큰 Kimi K3.1과 동점을 이뤘다. 이 정도 점수를 내는 기존 오픈 모델은 GPU 클러스터가 필요하지만, Nano는 GPU 한 장이면 충분해 모든 기업 보안 팀이 사내에서 직접 돌릴 수 있다.

사이버 역량은 **양날의 검**이다. 취약점을 찾아 패치하는 기술은 곧 그것을 악용하는 기술이기도 하다. 이에 실제 시스템에 해를 끼치려는 요청은 단호히 거부하도록 명시적으로 학습시켰다. 내부 안전 테스트와 외부 벤치마크(CyberSecEval 4, StrongREJECT, JailbreakBench)의 사이버 과제 모두에서 Mistral 5 Flash와 Nano는 프론티어 오픈 가중치 모델 중 악의적 요청 거부율이 가장 높다.

| 거부율 | Nano | Flash | DeepSeek V4.1 Flash 1214 | Kimi K3.1 Pro |
|---|---|---|---|---|
| CyberSecEval 4 | 81.8% | 82.3% | 54.5% | 66.2% |
| StrongREJECT 사이버 부분집합 | 97.7% | 98.4% | 92.6% | 95.8% |
| JailbreakBench 사이버 부분집합 | 100.0% | 100.0% | 95.5% | 97.7% |

레드팀·침투 테스트 같은 정당한 공격적 보안 업무에 대해서는 KYC 절차를 거친 검증된 파트너에 한해 Cyber Program을 통해 모델 접근을 지원한다.

## 8. 라이선스와 가격

- 가중치: Hugging Face(`mistralai/NemoChonk-Flash-422B-A24B-Preview`)에서 내려받을 수 있으며, OpenRouter와 Mistral 플랫폼에서도 즉시 사용 가능
- **Mistral Ecosystem Open-Weight 5 라이선스**(수정 MIT): 모델 호스팅 사업자나 대기업처럼 대규모 상업적 수익을 창출하는 경우가 아니라면 무료. 테스트와 벤치마킹은 자유롭게 허용
- Preview 가격:
  - **Flash**: 입력 $0.21/1M 토큰, 캐시 입력 $0.025/1M 토큰, 출력 $0.60/1M 토큰
  - **Nano**: 입력 $0.105/1M 토큰, 캐시 입력 $0.0125/1M 토큰, 출력 $0.30/1M 토큰
- Mistral Vibe의 모든 유료 사용자가 즉시 체험·배포·커스터마이징 가능

NemoChonk는 Mistral 5 패밀리의 첫 두 모델일 뿐이다. Mistral은 NVIDIA와 함께 오픈 프론티어를 더 빠르고, 더 똑똑하고, 더 묵직하게(chonkier) 키워 나가겠다고 밝혔다.
