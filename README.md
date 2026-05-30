# k-marketinsight.com 사용설명서

> **대상**: 이 문서는 제3자가 k-marketinsight.com 서비스를 이해하고 운영할 수 있도록 작성되었습니다.
> **기준일**: 2026-05-31
> **코드 기반으로 확인된 내용만 기술합니다.**

---

## 목차

1. [프로젝트 개요 & 방향성](#1-프로젝트-개요--방향성)
2. [시스템 아키텍처](#2-시스템-아키텍처)
3. [데이터 파이프라인](#3-데이터-파이프라인)
4. [AI 분석 & 스코어링 로직](#4-ai-분석--스코어링-로직)
5. [데이터베이스 구조 (Supabase)](#5-데이터베이스-구조-supabase)
6. [프론트엔드 구현 (Next.js / Vercel)](#6-프론트엔드-구현-nextjs--vercel)
7. [B2B API & 플랜 체계](#7-b2b-api--플랜-체계)
8. [인프라, 운영 & 보안](#8-인프라-운영--보안)

---

## 1. 프로젝트 개요 & 방향성

### 무엇을 만드는가

k-marketinsight.com은 한국 주식시장(KOSPI·KOSDAQ) 상장기업의 공시(DART) 데이터를 AI로 분석해 **정량적 투자 시그널**을 생성하고, 이를 REST API로 제공하는 B2B 데이터 플랫폼이다.

한국 금융 공시는 한국어로만 제공되고 비정형 HTML/XML 형태다. 이를 처리하는 파이프라인을 자체 구축해 영문 구조화 데이터(JSON)로 변환하고, AI 감성 점수·임팩트 점수·시그널 태그를 부착해 퀀트 펀드·핀테크·리서치 기관이 바로 모델에 투입할 수 있는 형태로 제공한다.

### 타겟 고객

| 고객 유형 | 사용 목적 |
|---|---|
| 퀀트 펀드 / 시스템 트레이더 | 이벤트 드리븐 팩터 모델에 AI 시그널 통합 |
| 핀테크 플랫폼 | 앱 내 한국 기업 공시 요약·감성 배지 표시 |
| 리서치·학술 기관 | 한국 이벤트 연구, 횡단면 수익률 분석 |
| 컴플라이언스·리스크 팀 | 실시간 법적 리스크·희석 이벤트 모니터링 |

### 수익 모델

- **B2B API 구독** (핵심): Starter $99/월, Pro $299/월, Enterprise 문의
- **결제 시스템**: Paddle (웹훅 기반 플랜 자동 전환)
- 리드 수집 → 영업 전환 (`/api-access` 페이지)

### 장기 로드맵 (CLAUDE.md 기준)

| 시기 | 목표 |
|---|---|
| 2026-05 ✅ | Daily Digest 이메일 (무료 유저 리텐션) |
| 2026-06 | `/company/[ticker]` SEO 페이지 (검색 유입) |
| 2026-07 | `/trending` 공개 대시보드 (소셜 공유) |
| 2026-08+ | 기관 B2B 영업 본격화 |

---

## 2. 시스템 아키텍처

### 전체 데이터 흐름

```
[외부 데이터 소스]
  DART Open API (FSS)       — 한국 공시 원문 XML/HTML
  data.go.kr API            — 주식 시세 OHLCV (금융위원회)
  한국은행 ECOS API          — 외국인 순매수 지표
        │
        ▼
[GitHub Actions] — .github/workflows/trigger.yml
  평일 KST 07:30~15:45, 15분 간격 실행
  ┌─────────────────────┬──────────────────────────┐
  │  prod-collect job   │   prod-analyze job        │
  │  (취소 허용)         │   (취소 금지, 큐잉)        │
  │  dart_crawler.py    │   auto_analyst.py          │
  │  fetch_market_data  │   └→ Gemini 2.5 Flash      │
  │  fetch_ecos_...     │   compute_base_score.py    │
  └─────────────────────┴──────────────────────────┘
        │
        │  EOD 배치 (수동 trigger, KST 16:30+)
        │  compute_sector_signals.py
        │  compute_market_radar.py
        │  compute_alpha_score.py
        │  backfill_prices.py → event_stats 집계
        │  compute_backtest.py
        │  post_telegram.py
        │  send_twitter_digest.py
        │  send_digest.py (Free/Starter 유저 이메일)
        ▼
[Supabase PostgreSQL]
  disclosure_insights  — 핵심 공시+AI 분석 테이블
  companies            — 종목 기본정보
  sector_signals       — 섹터별 시그널
  market_radar         — 시장 레이더
  daily_indicators     — 외국인·시장 지표
  event_stats          — 이벤트 유형별 수익률 통계
  scores_log           — 종목별 스코어 이력
  users                — 유저 (plan, api_key 포함)
  api_usage_daily      — API 호출량 추적
  leads                — 영업 리드
        │
        ▼
[Vercel — Next.js 앱]
  프론트엔드 + B2B API Routes (/api/v1/*)
  ISR 캐시 (페이지별 revalidate)
  Redis 캐시 (B2B API — ioredis, KV_URL/REDIS_URL)
        │
        ▼
  k-marketinsight.com
```

### 인프라 구성 요약

| 레이어 | 기술 | 비고 |
|---|---|---|
| 프론트엔드 배포 | **Vercel** | Next.js 16, App Router |
| 데이터베이스 + 인증 | **Supabase** | PostgreSQL + Auth + RLS |
| 파이프라인 스케줄러 | **GitHub Actions** | 무료 tier, 15분 간격 |
| AI 분석 LLM | **Gemini 2.5 Flash** | google-genai SDK |
| 이메일 | **Resend** | 트랜잭션 + 다이제스트 |
| 알림 | **Telegram Bot API** | 시그널 게시 + 장애 알림 |
| API 캐시 | **Redis (ioredis)** | KV_URL 또는 REDIS_URL |
| 에러 모니터링 | **Sentry** | 프론트엔드 + Edge |
| 결제 | **Paddle** | 웹훅 → 플랜 자동 전환 |
| Railway / FastAPI | **미사용** | dead code (삭제 보류) |

---

## 3. 데이터 파이프라인

### 3-1. DART 공시 수집 (`dart_crawler.py`)

**실행 주기**: GitHub Actions `prod-collect` job — 평일 15분마다

**필터 설계 (allowlist 방식)**

DART 일 ~2,300건 원문 → 필터 후 100~200건만 수집

```
allowlist (포지티브 필터) — 아래 키워드 중 하나라도 포함 시 수집 대상:
  계약류: 단일판매ㆍ공급계약체결, 공급계약체결, 수주공시
  희석류: 유상증자결정, 전환사채권발행결정, 신주인수권부사채권발행결정, 교환사채권발행결정
  자사주: 자기주식취득결정, 자기주식처분결정, 자기주식취득신탁계약체결결정
  배당:   현금ㆍ현물배당결정, 현금배당결정, 주식배당결정
  M&A:    합병결정, 분할결정, 주식의포괄적교환/이전
  법적:   소송등의판결
  투자:   타법인주식및출자증권취득/처분결정, 유형자산취득/처분결정
  임원:   임원의변동, 대표이사의변동
  실적:   사업보고서, 반기보고서, 분기보고서

2차 필터 (수집 후 추가 제외):
  is_noise_corp()      — 스팩·펀드·리츠·자산운용사 종목 제외
  is_executive_noise() — 임원변동 중 사외이사·감사만인 경우 제외
```

**본문 추출 방식**

DART 공시 본문은 두 가지 경로로 추출한다:

1. **ZIP API** (`opendart.fss.or.kr/api/document.xml`) → 첨부 XML 내 텍스트
2. **DART 뷰어 폴백** → `viewer.dart.fss.or.kr/main/main.do?rcpNo=...`
   - HTML에서 `dcmNo` 추출 → 문서 본문 요청
   - `treeData = []` (빈 구조) 공시 유형(단일판매·공급계약 등)은 dcmNo 없이 HTML 텍스트 직접 추출
   - 실제 실패(CAPTCHA·차단)와 구조적 차이를 구분 → `_viewer_fail_count` 오경보 방지

**Supabase 저장 컬럼 (주요)**

`disclosure_insights` 테이블에 upsert:
- `rcept_no` (unique key), `stock_code`, `corp_name`, `rcept_dt`
- `report_nm` (원문 한국어 제목), `content` (추출된 본문)
- `status`: `pending` → AI 분석 후 `completed`
- 이후 AI 분석 결과 컬럼들로 업데이트

---

### 3-2. 시세 & 지표 수집

| 스크립트 | 데이터 소스 | 수집 내용 |
|---|---|---|
| `fetch_market_data.py` | data.go.kr (금융위원회) | OHLCV, 시가총액, 외국인 보유비율 |
| `fetch_ecos_foreign_flow.py` | 한국은행 ECOS API | 외국인 순매수 KOSPI·KOSDAQ |
| `fetch_index_data.py` | (EOD만) | KOSPI·KOSDAQ·KOSPI200 지수 시세 |
| `fetch_corp_name_en.py` | Gemini (번역) | 기업 영문명 보강 (일 100건씩 점진 처리) |

> ⚠️ **대차잔고 데이터**: 금융위원회가 2026-04-20부로 상업용 수집을 금지함.
> `fetch_loan_data.py`, `compute_loan_pressure.py` 비활성화.
> `final_score ≈ base_score` (loan_weight = 0).

---

### 3-3. GitHub Actions 스케줄 구조

```yaml
# .github/workflows/trigger.yml
on:
  schedule:
    - cron: "30,45 22 * * 0-4"   # KST 07:30, 07:45 (장 전 예열)
    - cron: "*/15 23 * * 0-4"    # KST 08:00~08:45
    - cron: "*/15 0-6 * * 1-5"   # KST 09:00~15:45 (장 중)
    - cron: "0 1 15 * *"         # 매월 15일 sector_macro 점검
```

**두 job이 병렬 실행됨:**

| Job | concurrency | timeout | 역할 |
|---|---|---|---|
| `prod-collect` | cancel-in-progress: **true** | 90분 | DART 수집 + 시세 + 외국인지표 |
| `prod-analyze` | cancel-in-progress: **false** | 30분 | AI 분석 + 스코어 계산 |

수집은 최신 데이터 우선(취소 허용), 분석은 반드시 완료(큐잉 후 순차 실행).

**EOD 배치 (수동 trigger 또는 별도 workflow)**

장 마감 후 KST 16:30+ 실행. 순서:
1. 종가 시세 수집 (`fetch_market_data.py`)
2. 지수 시세 수집 (`fetch_index_data.py`)
3. 외국인 순매수 수집
4. 영문사명 보강 100건
5. AI 백필 (`backfill_scores.py` — 누락 건 보완)
6. BaseScore 계산
7. 섹터 시그널 집계
8. 시장 레이더 집계
9. 알파스코어 계산
10. 수익률 백필 (`backfill_prices.py --days 30`) + event_stats 재집계
11. 백테스트 갱신
12. Telegram 시그널 게시
13. Twitter 이메일 초안 발송
14. Daily Digest 이메일 (Free/Starter 유저)

---

## 4. AI 분석 & 스코어링 로직

### 4-1. AI 분석 (`auto_analyst.py`)

**LLM**: Gemini 2.5 Flash (`gemini-2.5-flash`, `google-genai` SDK)
**환경변수**: `GEMINI_API_KEY`
**실행 제한**: `--limit 100 --single-pass` (비용 제어)

**스킵 필터 (`_should_skip_report`)**: 아래 유형은 AI 분석 없이 건너뜀

- 정기보고서 (사업/반기/분기보고서) — 토큰 비용 과다, 이미 공개 정보
- 의결권·지분 변동 보고서 — 정형화, 트레이딩 시그널 없음
- ELS/DLS 파생결합증권 — 주식 희석 아님
- 기재정정 (단, 유상증자·CB·BW·합병·분할은 화이트리스트로 예외 통과)

**AI 출력 스키마 (JSON)**

```json
{
  "report_nm": "영문 번역 제목 (전문 금융 용어 사용)",
  "headline": "핵심 요약 (50자 이내 영문)",
  "event_type": "EARNINGS | CONTRACT | DILUTION | BUYBACK | DISPOSAL | DIVIDEND | MNA | LEGAL | CAPEX | EXECUTIVE_CHANGE | OTHER",
  "sentiment_score": -1.0 ~ +1.0,
  "short_term_impact_score": 1 ~ 5,
  "financial_impact": "POSITIVE | NEGATIVE | NEUTRAL",
  "ai_summary": "500자 이내 영문 투자 분석 ([Context]→[Key Figures]→[Opinion/Risk])",
  "key_numbers": ["• Revenue: 340B KRW", "• Dilution: 15.2%", ...],
  "risk_factors": "영문 리스크 요인"
}
```

**이벤트 타입 분류 기준 (11종)**

| event_type | 설명 |
|---|---|
| EARNINGS | 실적 발표, 분기·반기·사업 보고서 |
| CONTRACT | 수주, 대규모 계약, MOU, 공급계약 |
| DILUTION | 유상증자, CB(전환사채), BW(신주인수권부사채) 발행 |
| BUYBACK | 자기주식 취득·소각 (주주환원 신호) |
| DISPOSAL | 자기주식 처분 (주식 공급 증가 — 약세 신호) |
| DIVIDEND | 현금·주식 배당 결정 |
| MNA | 합병, 인수, 분할, 타법인 지분 취득 |
| LEGAL | 소송 판결, 규제 조치, 과징금 |
| CAPEX | 설비투자, 공장 신증설, 유형자산 취득 |
| EXECUTIVE_CHANGE | CEO·C-Level 선임·사임·해임 |
| OTHER | 위 어느 항목에도 해당하지 않는 공시 |

---

### 4-2. BaseScore 계산 (`compute_base_score.py`)

```
s   = ((sentiment_score + 1) / 2) × 40        → 0~40점 (감성 컴포넌트)
i   = (short_term_impact_score / 5) × 30       → 0~30점 (중요도 컴포넌트)
e   = 이벤트 수익률 Z-score 기반 컴포넌트      → 0~30점 (역사적 반응)
      sample_size < 10  → 중립 15점
      sample_size 10~29 → 부분 신뢰도 적용
      sample_size ≥ 30  → 완전 가중치

base_score_raw = s + i + e
base_score     = clamp(raw, 0, 100)

final_score    = base_score × (1 - loan_weight)
※ 2026-04-20 대차잔고 수집 중단 → loan_weight = 0 → final_score = base_score
```

**signal_tag 판별 (우선순위 순)**

```
⚖️ Legal Alert     : event_type = LEGAL
⚠️ Dilution Risk   : DILUTION + 희석 엔진 score > 0.15 AND sentiment < -0.2
📉 Earnings Miss   : EARNINGS + sentiment ≤ -0.4 AND base_score ≤ 45
🔥 High Conviction : base_score ≥ 63 AND sentiment ≥ 0.5
🚀 Earnings Beat   : EARNINGS + sentiment ≥ 0.5 AND base_score ≥ 59
📋 Major Contract  : CONTRACT + sentiment ≥ 0.4 AND base_score ≥ 59
🔄 Buyback Signal  : BUYBACK + sentiment ≥ 0.3 AND base_score ≥ 55
🤝 M&A Activity    : MNA + sentiment ≥ 0.35 AND base_score ≥ 56
⛔ High Risk        : base_score ≤ 40 AND sentiment ≤ -0.5
```

---

### 4-3. AlphaScore 계산 (`compute_alpha_score.py`)

EOD 배치에서 최종적으로 계산되는 종합 점수:

```
alpha_score =
    base_score   × 0.50   ← 개별 공시 퀄리티
  + sector_score × 0.20   ← 섹터 강도 (sector_signals)
  + market_score × 0.10   ← 시장 방향성 (Bullish→75 / Neutral→50 / Bearish→25)
  + regime_score × 0.20   ← 거시 환경 (외국인 순매수 기반 RISK_ON)

이론 범위: 2.5 (최소) ~ 97.5 (최대)

해석:
  ≥ 80 : Strong   (강한 긍정)
  ≥ 65 : Positive (긍정)
  ≥ 50 : Neutral  (중립)
  ≥ 35 : Weak     (약한 부정)
  <  35 : Avoid   (회피)
```

---

### 4-4. 섹터 시그널 (`compute_sector_signals.py`)

18개 KSIC 섹터별 집계:

```
섹터 score = (win_rate × 60 + normalized_return × 40) × regime_weight
  win_rate         : 최근 N일 base_score 기준 상승 비율
  normalized_return: future_return_3d 정규화 평균
  regime_weight    : 0.8 (RISK_OFF) ~ 1.2 (RISK_ON)
    RISK_ON 기준: 공시일 직전 3영업일 foreign_net_buy_kospi 합계 > 0
```

---

## 5. 데이터베이스 구조 (Supabase)

### 핵심 테이블

| 테이블 | 역할 | 주요 컬럼 |
|---|---|---|
| `disclosure_insights` | 공시 + AI 분석 메인 | rcept_no, stock_code, corp_name, report_nm, content, status, sentiment_score, event_type, base_score, final_score, alpha_score, signal_tag, headline, ai_summary, key_numbers, risk_factors |
| `companies` | 종목 기본정보 | stock_code, corp_name, corp_name_en, sector_en, market_type |
| `sector_signals` | 섹터별 시그널 | sector_name, date, score, signal (Bullish/Neutral/Bearish), confidence |
| `market_radar` | 시장 레이더 | date, market_signal, top_sector, kospi_change, total_disclosures |
| `daily_indicators` | 시장 지표 | date, foreign_net_buy_kospi, foreign_net_buy_kosdaq |
| `event_stats` | 이벤트 수익률 통계 | event_type, avg_5d_return, avg_20d_return, std_5d, sample_size |
| `scores_log` | 스코어 이력 | stock_code, date, base_score, final_score, future_return_3d |
| `market_index_history` | 지수 시세 이력 | date, kospi, kosdaq, kospi200 |
| `users` | 유저 | id, email, plan, api_key |
| `api_usage_daily` | API 호출 추적 | user_id, date, call_count |
| `leads` | 영업 리드 | email, use_case, plan_interest |
| `loan_stats` | 대차잔고 (비활성) | — (2026-04-20 수집 중단) |

### RLS 정책 원칙

- **프론트엔드(anon/authenticated)가 직접 읽는 테이블** → SELECT 정책 명시 + GRANT
- **서비스 롤(service_role) 전용 내부 테이블** → RLS만 활성화, 정책 없음 (service_role은 자동 bypass)
- **사용자별 데이터** → `auth.uid() = user_id` 조건 필수

```sql
-- 신규 테이블 생성 시 반드시 포함할 패턴 (2026-10-30 이후 auto-grant 제거 대응)
ALTER TABLE public.new_table ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Public read new_table" ON public.new_table FOR SELECT USING (true);
GRANT SELECT ON public.new_table TO anon, authenticated;
```

---

## 6. 프론트엔드 구현 (Next.js / Vercel)

### 6-1. 페이지 구조

```
frontend/app/
├── page.tsx                          → 랜딩 홈 (/)
│                                       revalidate = 300s (LiveEvents 최신화)
├── (auth)/
│   ├── login/                        → 로그인 (/login)
│   ├── signup/                       → 회원가입 (/signup)
│   └── forgot-password/
├── (marketing)/
│   ├── api-access/                   → B2B 리드 랜딩 (/api-access)
│   ├── api-docs/                     → API 레퍼런스 (/api-docs) — 'use client'
│   │   └── layout.tsx                → metadata + canonical 제공 (서버 wrapper)
│   ├── datasets/                     → 데이터셋 소개 (/datasets)
│   ├── pricing/                      → 308 리다이렉트 → /
│   └── terms/ privacy/ refund-policy/
├── (protected)/                      → 로그인 필수 (proxy.ts 검사)
│   ├── dashboard/                    → 대시보드 (/dashboard)
│   ├── bookmarks/                    → 북마크 목록
│   ├── api-key/                      → API 키 발급·조회
│   └── usage/                        → API 사용량 확인
├── disclosures/
│   ├── page.tsx                      → 공시 목록 (공개)
│   ├── [id]/                         → 공시 상세 (공개)
│   └── signals/                      → 시그널 목록
├── signal/[id]/                      → SEO 공시 상세 (공개)
│                                       JSON-LD: NewsArticle
│                                       revalidate = 3600s
├── stock/[code]/                     → 종목별 페이지
├── korea-earnings-signals/           → SEO 랜딩 (EARNINGS 이벤트)
├── korea-contract-signals/           → SEO 랜딩 (CONTRACT 이벤트)
└── korea-dilution-filings/           → SEO 랜딩 (DILUTION 이벤트)
```

### 6-2. 미들웨어 (`proxy.ts`)

> ⚠️ **Next.js 16 이후 미들웨어 파일명은 `proxy.ts`** (middleware.ts는 deprecated)

처리 순서:

```
1. vercel.app 도메인 → X-Robots-Tag: noindex (스테이징 SEO 차단)
2. X-API-Key 헤더 또는 ?api_key= 존재 + /api/v1/* → 직통 (B2B 요청)
3. /api/cron/*, /api/admin/* → Authorization: Bearer {CRON_SECRET_TOKEN} 검증
   (단, /api/cron/trigger-batch 는 ?secret= 자체 인증 사용 — 위 검증 제외)
4. Public 경로 목록 → 통과 (인증 없이 접근 가능)
5. /login, /signup, /forgot-password → 통과 (클라이언트에서 리다이렉트 처리)
6. 세션 없음 → /login?redirectTo={pathname} 리다이렉트
```

**Public 경로 목록 (주요)**

```
/, /auth/*, /forgot-password
/api/v1/*, /api/disclosures/latest, /api/financials/*, /api/short/*
/api/market-radar-widget, /api/hot-stocks
/api/request-access, /api/contact
/disclosures, /disclosures/*, /signal/*
/korea-earnings-signals, /korea-contract-signals, /korea-dilution-filings
/api-access, /api-docs, /datasets, /terms, /privacy, /refund-policy, /pricing
/sitemap.xml, /sitemap/*, /robots.txt, /monitoring
```

### 6-3. UI/UX 컨셉

- **색상 팔레트**: 배경 `#0B0F14` (다크), 강조색 `#00D4A6` (민트 그린)
- **타이포**: 시스템 sans-serif, 코드는 모노스페이스
- **컴포넌트 패턴**: 카드 기반 (`bg-[#121821]`, `border-gray-800`), hover 시 border 밝아짐
- **반응형**: Tailwind 기준, `md:` breakpoint에서 그리드 전환

### 6-4. SEO 구조

- **canonical**: 모든 페이지가 자체 canonical 보유 (루트 layout에서 상속 금지)
- **JSON-LD**: 루트 layout → `SoftwareApplication`, 시그널 상세 → `NewsArticle`
- **sitemap.ts**: 정적 경로 + 동적 signal/[id] (revalidate 3600s)
- **robots.txt**: /disclosures (인증 필요 페이지) 제외, /signal/* 허용
- **llms.txt**: LLM 크롤러 허용/차단 경로 명시 (`public/llms.txt`)
- **시그널 타이틀**: 동적 길이 계산으로 59자 이내 유지

```typescript
// signal/[id]/generateMetadata 타이틀 공식
const SUFFIX = ' | K-MarketInsight'    // 18자
const MID = ` — ${corp_name}`          // 4 + corp_name 길이
const available = 59 - SUFFIX.length - MID.length
const titleBase = rawTitle.length > available
  ? rawTitle.slice(0, Math.max(available - 1, 10)) + '…'
  : rawTitle
```

### 6-5. 캐시 레이어

| 레이어 | 기술 | TTL | 비고 |
|---|---|---|---|
| 페이지 ISR | Vercel Edge | 페이지별 `revalidate` | 홈 300s, 시그널 3600s |
| B2B API | Redis (ioredis) | 엔드포인트별 | 없으면 직접 DB (fail-open) |
| 유저 플랜 배지 | localStorage | 세션 유지 | 로그아웃 시 삭제 |

```
B2B API Redis TTL:
  /api/v1/disclosures    → 300s  (5분)
  /api/v1/events         → 3600s (60분)
  /api/v1/market-radar   → 900s  (15분)
  /api/v1/sector-signals → 600s  (10분)
```

---

## 7. B2B API & 플랜 체계

### 7-1. 엔드포인트 목록

모두 `frontend/app/api/v1/` 에 Next.js Route Handler로 구현됨 (FastAPI/Railway 미사용).

| 엔드포인트 | 설명 | 최소 플랜 |
|---|---|---|
| `GET /api/v1/disclosures` | 공시 + AI 분석 결과 목록 | starter |
| `GET /api/v1/events` | 이벤트 유형별 수익률 통계 + 최근 이벤트 | developer |
| `GET /api/v1/market-radar` | 시장 레이더 (Bullish/Neutral/Bearish) | developer |
| `GET /api/v1/sector-signals` | 18개 섹터별 시그널 | developer |
| `GET /api/v1/performance/summary` | 백테스트 성과 요약 | pro |
| `GET /api/v1/performance/trades` | 개별 트레이드 내역 | pro |
| `GET /api/v1/performance/equity-curve` | 자산 곡선 | pro |
| `GET /api/v1/signal-performance` | 시그널별 성과 | pro |

### 7-2. 인증 방식

```
헤더: X-API-Key: <api_key>
또는  쿼리: ?api_key=<api_key>

→ users 테이블 api_key 컬럼 조회
→ 플랜 확인 → Rate Limit 확인
```

### 7-3. 플랜 & Rate Limit

| 플랜 | 호출 한도 | 이력 조회 | 컬럼 접근 |
|---|---|---|---|
| free | 50회/일 | 0일 | /v1/ 실질 불가 |
| starter (`developer` 동의어) | 10,000회/월 | 3일 | 기본 필드 + 스코어 |
| pro | 100,000회/월 | 30일 | risk_factors 포함 전체 |
| enterprise | 1,000,000회/월 | 무제한 | 문의 |

Rate Limit 초과 시 429 반환:
```json
{
  "error": "Rate limit exceeded.",
  "plan": "starter",
  "used": 10000,
  "limit": 10000,
  "reset": "2026-07-01",
  "upgrade_url": "https://k-marketinsight.com/pricing"
}
```

### 7-4. `/api/v1/disclosures` 쿼리 파라미터

| 파라미터 | 타입 | 설명 |
|---|---|---|
| `date_from` / `date_to` | YYYY-MM-DD | 조회 기간 (플랜별 최대 일수 제한) |
| `stock_code` | string | 종목 코드 필터 |
| `event_type` | string | EARNINGS, CONTRACT 등 |
| `sentiment` | string | POSITIVE, NEGATIVE, NEUTRAL |
| `signal_tag` | string | 🔥 High Conviction 등 (이모지 포함) |
| `alpha_score_min` | float | 최소 알파스코어 |
| `sort_by` | string | rcept_dt, final_score, base_score, alpha_score |
| `limit` | int | 1~200 (기본 50) |

### 7-5. 결제 (Paddle)

- 웹훅: `POST /api/paddle/webhook`
- 결제 완료 → `users.plan` 자동 업데이트 → `users.api_key` 자동 생성
- 성공 시 API 키 준비 이메일 자동 발송 (Resend)
- 관리자 API 키 수동 발급: `POST /api/admin/generate-api-key`

---

## 8. 인프라, 운영 & 보안

### 8-1. 환경변수 전체 목록

모든 키는 `.env.local` (로컬, gitignore), Vercel 환경변수, GitHub Actions Secrets에 관리. **소스코드에 절대 하드코딩 금지.**

| 변수명 | 용도 | 설정 위치 |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase 프로젝트 URL | Vercel + local |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon 키 | Vercel + local |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase 서비스 롤 (서버 전용) | Vercel + GitHub Secrets + local |
| `GEMINI_API_KEY` | Gemini 2.5 Flash AI 분석 | GitHub Secrets + local |
| `DART_API_KEY` | DART Open API | GitHub Secrets + local |
| `PUBLIC_DATA_API_KEY` | data.go.kr 주식시세 API | GitHub Secrets + local |
| `ECOS_API_KEY` | 한국은행 ECOS API | GitHub Secrets + local |
| `RESEND_API_KEY` | 이메일 발송 | Vercel + GitHub Secrets + local |
| `TELEGRAM_BOT_TOKEN` | Telegram 봇 | GitHub Secrets + local |
| `TELEGRAM_CHANNEL_ID` | Telegram 채널 ID | GitHub Secrets + local |
| `CRON_SECRET_TOKEN` | /api/cron/*, /api/admin/* 인증 | Vercel + local |
| `KV_URL` 또는 `REDIS_URL` | Redis (B2B API 캐시) | Vercel + local |
| `PADDLE_API_KEY` | Paddle 결제 | Vercel + local |
| `PADDLE_WEBHOOK_SECRET` | Paddle 웹훅 검증 | Vercel |
| `NEXT_PUBLIC_PADDLE_CLIENT_TOKEN` | Paddle 프론트엔드 | Vercel + local |
| `NEXT_PUBLIC_PADDLE_ENVIRONMENT` | sandbox / production | Vercel + local |
| `NEXT_PUBLIC_SENTRY_DSN` | Sentry 에러 모니터링 | Vercel + local |
| `SENTRY_AUTH_TOKEN` | Sentry 소스맵 업로드 | Vercel (CI) |

### 8-2. 보안 규칙

**시크릿 절대 하드코딩 금지**
- 모든 API 키·토큰은 환경변수 참조만
- `.claude/settings.local.json` git 추적 금지 (로컬 권한 캐시, 실행 명령 기록됨)

**GitHub Secret Scanning Alert 처리**
1. Alert 발견 → 해당 키 즉시 rotate (Supabase Dashboard → API → Reset)
2. Rotate 확인 후 Alert를 `resolved / revoked` 처리

**보안 헤더 (`vercel.json`)**
```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: (Vercel Edge 레벨 적용)
```

**Supabase RLS 점검**
```
세션 시작 시 또는 대규모 DB 변경 후:
Supabase MCP → get_advisors(type: "security")
```

### 8-3. 운영 체크리스트

**일상 (GitHub Actions 자동)**
- 평일 15분마다: DART 수집 → AI 분석 → 스코어 계산
- 평일 EOD: 섹터·시장 집계 → Telegram 게시 → 이메일 발송

**수동으로 해야 하는 것**

| 항목 | 명령 |
|---|---|
| EOD 배치 수동 실행 | GitHub Actions → `trigger.yml` → `workflow_dispatch` → mode=eod |
| 대량 백필 실행 | 사용자 승인 후: `python scripts/run_daily_batch.py --backtest --limit 500` |
| Twitter 게시 | `python scripts/post_tweet.py --dry-run --limit 5` → 내용 확인 후 수동 게시 |
| DB 성능 점검 | Supabase Dashboard → Table Editor → VACUUM ANALYZE |
| sector_macro 갱신 | 매월 15일 Actions 경고 발생 시 수동 업데이트 |

**배치 실행 원칙 (CLAUDE.md 규칙)**
- `auto_analyst.py` 실행 시 반드시 사용자 명시적 승인 후 실행
- 항상 `--single-pass` 포함 (무한루프 방지)

### 8-4. 모니터링

**Telegram 알림 항목**
- `⚠️ DART 뷰어 폴백 실패율 급등` → `_viewer_fail_count / _viewer_try_count > 50%`면 경고
  - 진짜 실패(CAPTCHA/차단) vs 구조적 차이(단일판매 등 treeData 빈 공시) 구분 필요
- EOD 배치 완료 후 고득점 시그널 게시

**Sentry**: 프론트엔드 에러 + Edge 런타임 에러 수집

**`/api/health`**: DB 연결 + 서비스 상태 체크 엔드포인트 (Edge 런타임)

### 8-5. TypeScript 빌드 검증 (커밋 전 필수)

```bash
cd ~/stockplatform/frontend && npx tsc --noEmit 2>&1 | grep -E "error TS"
# 출력 없어야 커밋 가능
```

### 8-6. 브랜치 정책

- 모든 작업은 `claude/dev` 단일 브랜치에서 진행
- `main`에 직접 커밋 금지
- 새 `claude/*` 브랜치 신규 생성 금지

### 8-7. 자주 발생하는 트러블슈팅

| 증상 | 원인 | 해결 |
|---|---|---|
| Telegram `뷰어 폴백 실패율 급등` | 단일판매 등 구조적으로 treeData 빈 공시 유형 급증 | `_viewer_fail_count` 로직 확인, 실제 차단 여부 curl로 직접 확인 |
| `/disclosures` 목록 빈 배열 | 없는 컬럼명으로 필터 (예: `analyzed_at`) | 실제 컬럼명 확인 후 수정 (`updated_at` 등) |
| Supabase TypeScript `GenericStringError` | `types/database.ts` 구식 | Supabase MCP `generate_typescript_types` 재생성 |
| 빌드 에러 `Could not find declaration file` | 타입 미포함 패키지 | `types/패키지명.d.ts`에 `declare module '패키지명';` 추가 |
| `/disclosures` API 응답 10초+ | DB 인덱스 stale (Heap Fetches 급증) | `VACUUM ANALYZE disclosure_insights` 실행 |
| `next.config.ts` vs `middleware.ts` 경고 | Next.js 16 미들웨어 파일명 변경 | `proxy.ts` 사용 (middleware.ts 삭제 금지) |
| Paddle 웹훅 plan 미전환 | PADDLE_WEBHOOK_SECRET 불일치 | Vercel 환경변수 재확인 |

---

## 부록: 스크립트 목록

| 스크립트 | 역할 |
|---|---|
| `dart_crawler.py` | DART 공시 수집 |
| `auto_analyst.py` | Gemini AI 분석 |
| `compute_base_score.py` | BaseScore / FinalScore / signal_tag |
| `compute_sector_signals.py` | 18개 섹터 시그널 집계 |
| `compute_market_radar.py` | 시장 레이더 집계 |
| `compute_alpha_score.py` | 통합 알파스코어 |
| `compute_backtest.py` | event_macro_v1 백테스트 갱신 |
| `backfill_scores.py` | AI 분석 누락 건 보완 |
| `backfill_prices.py` | T+3/T+5 수익률 백필 + event_stats |
| `fetch_market_data.py` | data.go.kr 주식 시세 |
| `fetch_ecos_foreign_flow.py` | 한국은행 외국인 순매수 |
| `fetch_index_data.py` | KOSPI·KOSDAQ 지수 시세 |
| `fetch_corp_name_en.py` | 기업 영문명 보강 (Gemini 번역) |
| `run_daily_batch.py` | 배치 파이프라인 통합 실행 (`--collect`, `--analyze`, `--eod`, `--backtest`) |
| `post_telegram.py` | Telegram 시그널 게시 |
| `send_twitter_digest.py` | Twitter 초안 이메일 발송 |
| `send_digest.py` | Free/Starter 유저 Daily Digest |
| `check_processing_lag.py` | 처리 지연 메트릭 점검 |

---

*이 문서는 코드베이스 직접 탐색을 기반으로 작성되었습니다. 코드 변경 시 해당 섹션을 함께 업데이트해 주세요.*
