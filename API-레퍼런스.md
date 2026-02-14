# 📡 API 레퍼런스

## 기본 정보

| 항목 | 값 |
|------|---|
| **Base URL (로컬)** | `http://localhost:3000/api` |
| **Base URL (프로덕션)** | `https://prom-m-edu-backend.onrender.com/api` |
| **응답 형식** | JSON |
| **인증** | 없음 (공개 API) |

---

## 레슨 API

### GET `/api/lessons/:moduleId/:lessonId`
특정 레슨 데이터 조회

**요청 예시:**
```
GET /api/lessons/1/1-1
```

**응답:**
```json
{
    "module": { "id": 1, "title": "AI 기초와 프롬프트 이해" },
    "lesson": {
        "id": "1-1",
        "title": "LLM 작동 원리",
        "content": {
            "theory": "## LLM이란?...",
            "example": { "prompt": "...", "explanation": "...", "expectedOutput": "..." }
        },
        "quiz": [...],
        "practice": { "instruction": "...", "initialPrompt": "...", "hints": [...] }
    }
}
```

---

## 프롬프트 API

### POST `/api/prompt/analyze`
프롬프트 분석 — 제출한 프롬프트의 품질을 AI가 평가

**요청:**
```json
{
    "prompt": "스마트팜의 온도 데이터를 분석해줘",
    "context": "농업 분야 데이터 분석"
}
```

**응답:**
```json
{
    "score": 65,
    "feedback": "구체적인 분석 방법, 출력 형식을 명시하면 더 좋은 결과를 얻을 수 있습니다.",
    "suggestions": [
        "분석 기간을 명시하세요",
        "원하는 출력 형식(표, 그래프 등)을 지정하세요"
    ],
    "improved_prompt": "최근 30일간의 스마트팜 온도 센서 데이터를..."
}
```

### POST `/api/prompt/execute`
프롬프트 실행 — AI에게 프롬프트를 실행하고 결과 반환

**요청:**
```json
{
    "prompt": "다음 데이터를 분석해줘...",
    "model": "gpt-4o-mini"
}
```

**응답:**
```json
{
    "result": "분석 결과...",
    "tokens_used": 512,
    "model": "gpt-4o-mini"
}
```

---

## 오디오 API

### POST `/api/audio/generate`
학습 오디오 생성 (팟캐스트 스타일)

**요청:**
```json
{
    "lessonId": "1-1",
    "title": "LLM 작동 원리",
    "theoryText": "## LLM(Large Language Model)이란?..."
}
```

**응답 (OpenAI TTS 성공):**
```json
{
    "success": true,
    "audioUrl": "/audio/1-1.mp3",
    "script": [
        { "speaker": "A", "text": "안녕하세요! 오늘은 LLM에 대해..." },
        { "speaker": "B", "text": "LLM은 대규모 언어 모델로..." }
    ]
}
```

**응답 (폴백):**
```json
{
    "success": true,
    "fallback": true,
    "script": [...]
}
```

### GET `/api/audio/status?lessonId=:id`
오디오 파일 존재 여부 확인

**응답:**
```json
{
    "exists": true,
    "audioUrl": "/audio/1-1.mp3"
}
```

---

## 기업 분석 API

### POST `/api/enterprise/analyze`
기업 AI 활용 진단 분석

**요청:**
```json
{
    "companyName": "테크스타",
    "industry": "IT/소프트웨어",
    "employeeCount": 150,
    "currentAIUsage": "ChatGPT를 마케팅 팀에서 사용 중",
    "goals": "전사 AI 역량 강화"
}
```

**응답:**
```json
{
    "diagnosis": {
        "currentLevel": "초기 도입 단계",
        "score": 35,
        "strengths": ["마케팅 팀 선도 활용"],
        "gaps": ["체계적 교육 부재", "AI 거버넌스 미수립"]
    },
    "recommendations": [...],
    "roadmap": [...]
}
```

---

## 커리큘럼 생성 API

### POST `/api/curriculum/generate`
AI 맞춤형 커리큘럼 자동 생성

**요청:**
```json
{
    "industry": "금융",
    "role": "리스크 관리자",
    "level": "중급",
    "goals": "AI를 활용한 리스크 분석 자동화"
}
```

**응답:**
```json
{
    "curriculum": [
        {
            "id": 1,
            "title": "금융 AI 기초",
            "lessons": [...]
        }
    ]
}
```

---

## 에러 응답 형식

모든 API 에러는 다음 형식을 따릅니다:

```json
{
    "error": true,
    "message": "에러 설명",
    "status": 500
}
```

| HTTP 상태 | 의미 |
|----------|------|
| 200 | 성공 |
| 400 | 잘못된 요청 (필수 파라미터 누락) |
| 429 | 요청 제한 초과 (Rate Limit) |
| 500 | 서버 내부 오류 |

## Rate Limiting

- **기본 제한**: 100 requests / 15분 (IP당)
- **오디오 생성**: 10 requests / 15분
- **프롬프트 실행**: 30 requests / 15분
