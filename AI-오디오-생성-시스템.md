# 🎵 AI 오디오 생성 시스템

## 개요

AudioLessonService는 레슨 이론 텍스트를 **2인 팟캐스트 스타일 스크립트**로 변환한 후, **OpenAI TTS**로 자연스러운 음성 오디오를 생성합니다.

## 아키텍처

```
레슨 이론 텍스트
    │
    ▼
GPT-4o-mini (스크립트 생성)
    │  "진행자 A와 전문가 B의 대화 형식으로 
    │   이 내용을 팟캐스트 스크립트로 작성해줘"
    ▼
팟캐스트 스크립트 (JSON 배열)
    │  [{ speaker: "A", text: "..." }, 
    │   { speaker: "B", text: "..." }, ...]
    ▼
OpenAI TTS (gpt-4o-mini-tts)
    │  Speaker A → voice: "alloy"
    │  Speaker B → voice: "echo"
    ▼
MP3 오디오 파일 저장
    │  backend/public/audio/{lessonId}.mp3
    ▼
프론트엔드에서 재생
```

## API 엔드포인트

### POST `/api/audio/generate`
오디오 생성 요청

**요청:**
```json
{
    "lessonId": "1-1",
    "title": "LLM 작동 원리",
    "theoryText": "## LLM이란?..."
}
```

**응답 (성공):**
```json
{
    "success": true,
    "audioUrl": "/audio/1-1.mp3",
    "script": [
        { "speaker": "A", "text": "오늘은 LLM의 작동 원리에 대해..." },
        { "speaker": "B", "text": "네, LLM은 대규모 텍스트 데이터를..." }
    ]
}
```

**응답 (폴백 — API 키 없음):**
```json
{
    "success": true,
    "fallback": true,
    "script": [...]
}
```

### GET `/api/audio/status`
오디오 생성 상태 확인

**요청:** `?lessonId=1-1`

**응답:**
```json
{
    "exists": true,
    "audioUrl": "/audio/1-1.mp3"
}
```

## TTS 음성 설정

| 화자 | 역할 | OpenAI 음성 | 설명 |
|------|------|------------|------|
| Speaker A | 진행자 | `alloy` | 밝고 친근한 톤 |
| Speaker B | 전문가 | `echo` | 차분하고 전문적인 톤 |

## 폴백 메커니즘

```
1순위: OpenAI TTS API
    │
    ├── OPENAI_API_KEY 존재 → MP3 생성 → 파일 저장
    │
    └── OPENAI_API_KEY 없음 ──▶ 2순위: Web Speech API
                                    │
                                    └── 브라우저 내장 TTS로 실시간 읽기
                                        (speechSynthesis.speak())
```

## 파일 위치

```
backend/src/services/
└── audioLessonService.js    # 오디오 생성 서비스 (278줄)

backend/public/audio/
└── {lessonId}.mp3            # 생성된 오디오 파일

frontend/src/components/
├── AudioPlayer.jsx            # 오디오 전용 플레이어
└── VideoLessonPlayer.jsx      # 영상 + 오디오 통합 플레이어
```
