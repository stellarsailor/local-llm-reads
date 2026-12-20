# local-llm-reads

로컬 LLM 아키텍처·추론 공부 자료 모음. `summaries-ko/`는 각 자료의 한글 정리본, `tech-reports/`와 `papers/`는 1차 출처(공식 기술 보고서·논문) 원문 PDF다.

## tech-reports/ — 모델 기술 보고서·발표문

| 파일 | 내용 | 출처 |
|---|---|---|
| `qwen4-tech-report.pdf` | Qwen4 기술 보고서(GDN·QSA·MoE·Gated Residual 설계) | https://github.com/QwenLM/qwen4 (tech_report.pdf) |
| `deepseek-v4-tech-report.pdf` | DeepSeek-V4 / V4-Flash 기술 보고서(100만 토큰 컨텍스트) | https://arxiv.org/abs/2606.19348 |
| `deepseek-v4.1-flash-kv-cache.pdf` | DeepSeek-V4.1-Flash KV 캐시 최적화(SWA Bounded Replay) | https://arxiv.org/abs/2609.19969 |
| `deepseek-engram-conditional-memory.pdf` | DeepSeek Engram: N-gram 임베딩 O(1) 조회 조건부 메모리 | https://arxiv.org/abs/2601.07372 |
| `glm-5-tech-report.pdf` | GLM-5 기술 보고서(vibe coding -> agentic engineering, DSA) | https://arxiv.org/abs/2602.15763 |
| `kimi-k3-tech-report.pdf` | Kimi K3 기술 보고서(2.8T MoE, Delta Attention, Stable LatentMoE) | https://arxiv.org/abs/2607.24653 |
| `muse-glimmer-30b-tech-report.pdf` | Muse Glimmer 30B 기술 보고서(온디바이스 에이전틱, 32GB dense 설계) | https://arxiv.org/abs/2610.24628 |
| `muse-glimmer-1.5-evaluation-methodology.pdf` | Muse Glimmer 1.5 공식 평가 방법론 리포트 | https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology |
| `inkling-2-mini-official-blog.pdf` | Inkling 2 Mini 공식 발표(루프드 트랜스포머, 프루닝·힐링, 모니터링 연구) | https://thinkingmachines.ai/news/inkling-2-mini/ |
| `mistral-5-nemochonk-official-blog.pdf` | Mistral 5 Nano·Flash (NemoChonk) 공식 발표 | https://mistral.ai/news/mistral-5/ |
| `nanbeige4.3-3b-tech-report.pdf` | Nanbeige4.3-3B 기술 보고서(루프드 3B 소형 에이전트, on-policy distillation) | https://arxiv.org/abs/2612.22025 |
| `clover-35b-a3b-preview-tech-report.pdf` | Clover-35B-A3B-Preview 기술 보고서(Gated Delta + 블록 디퓨전 MoE) | https://arxiv.org/abs/2611.24636 |

## summaries-ko/ — 한글 정리본

| 파일 | 원문 |
|---|---|
| `qwen4-35b-a3b-ko.md` | https://helmcode.com/posts/qwen4-35b-a3b |
| `muse-glimmer-30b-tech-report-ko.md` | https://arxiv.org/abs/2610.24628 |
| `muse-glimmer-1.5-evaluation-methodology-ko.md` | https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology |
| `inkling-2-mini-ko.md` | https://thinkingmachines.ai/news/inkling-2-mini/ |
| `mistral-5-nemochonk-ko.md` | https://mistral.ai/news/mistral-5/ |

## papers/ — 순환 상태 계보 (읽기 순서대로)

| 파일 | 내용 | 출처 |
|---|---|---|
| `mamba-selective-state-spaces.pdf` | Mamba: 선택적 상태 갱신(selective SSM), 고정 크기 순환 상태 효시 | https://arxiv.org/abs/2312.00752 |
| `mamba2-ssd-structured-duality.pdf` | Mamba2/SSD: SSM-어텐션 duality 이론, GDN의 수학적 기반 | https://arxiv.org/abs/2405.21060 |
| `deltanet-delta-rule-parallel.pdf` | DeltaNet: delta rule 병렬화, 계보의 출발점 | https://arxiv.org/abs/2406.06484 |
| `gated-delta-networks-mamba2-delta-rule.pdf` | Gated Delta Networks: Mamba2 + delta rule, Qwen4·Kimi가 채택한 구조 | https://arxiv.org/abs/2412.06464 |
| `rwkv7-goose-dynamic-state.pdf` | RWKV-7 Goose: delta rule 기반 동적 상태 진화 | https://arxiv.org/abs/2503.14456 |
| `griffin-gated-recurrence-local-attention.pdf` | Griffin: 게이트 선형 순환 + 지역 어텐션 하이브리드의 선조 | https://arxiv.org/abs/2402.19427 |

## papers/ — 루프드 트랜스포머

| 파일 | 내용 | 출처 |
|---|---|---|
| `loopflash-looped-self-drafting.pdf` | LoopFlash: 루프 초기 판독 기반 자기 추측 디코딩 | https://arxiv.org/abs/2612.26350 |
| `helixloop-loop-transition-blocks.pdf` | HelixLoop: uniform 루핑 한계를 넘는 loop transition 블록 | https://arxiv.org/abs/2612.24497 |
| `deltaloop-residual-writes.pdf` | DeltaLoop: 루프에서 residual 쓰기 제어(attention residuals와 직결) | https://arxiv.org/abs/2612.22671 |
| `loopbit-low-bit-looped-llms.pdf` | LoopBit: dense 체크포인트를 저비트 루프드 모델로 변환 | https://arxiv.org/abs/2612.15928 |
| `dont-restart-the-loop-diffusion.pdf` | 루프드 디퓨전 LM에서 패스 사이 상태 유지 | https://arxiv.org/abs/2612.24815 |
| `coherent-parallel-drafting-looped.pdf` | 루프드 LM 병렬 초안의 refinement-sampling 불일치 해부 | https://arxiv.org/abs/2612.19421 |

## papers/ — 추측 디코딩

| 파일 | 내용 | 출처 |
|---|---|---|
| `zero-entropy-speculative-decoding.pdf` | zero entropy 스페큘레이티브 디코딩 | https://arxiv.org/abs/2612.25280 |
| `luckyspec-moe-spec-decoding.pdf` | 희소 MoE에서 윈도 인식 전문가 프루닝으로 추측 디코딩 가속 | https://arxiv.org/abs/2612.19204 |
| `dstill-block-diffusion-drafting.pdf` | 블록 디퓨전 초안 모델의 one-step 증류 | https://arxiv.org/abs/2610.27379 |

## 백업 후보 (아직 미수집)

- MoE 프루닝: KEEP, LORE, SPARE
- KV 캐시 압축: DEFECT, Healing Unlocks Deep Cross-Layer KV Cache Compression, GALA
- GDN 파생: DeltaFlow, Integral DeltaNet, Kalman Delta Networks
- Kimi Linear, FlashGDN

- 자료 수집일: 2026-12-05 (최초), 2026-12-20 (Inkling/Muse Glimmer/Mistral·구조 논문 21종 추가, 디렉토리 1레벨 정리)
