# n8n 기반 교육 보조 에이전트

## 기능

- 수업 자료를 읽어 루브릭 초안 생성 
- 교강사가 승인한 루브릭만 기준으로 학생 답안을 채점 

## 테스트 환경

- 모델: `gpt-oss:20b`
- 주요 폴더:
  - `/data/materials`: 수업 자료 입력
  - `/data/generated`: 루브릭 초안 출력
  - `/data/approved`: 교강사가 승인한 루브릭
  - `/data/answers`: 학생 답안 입력
  - `/data/results`: 채점 결과, 피드백, 분석 결과 출력

## 운영 경로 요약

```mermaid
flowchart TD
    A["/data/materials 수업 자료"] --> B["수업 자료 수집 및 루브릭 초안 생성 - 폴링 대체"]
    B --> C["/data/generated 루브릭 초안"]
    C --> D["교강사 검토 및 수정"]
    D --> E["/data/approved/rubric_approved.md"]
    F["/data/answers 학생 답안"] --> G["서술형 답안 채점 메인 파이프라인 - 폴링 대체"]
    E --> G
    G --> H["서술형 답안 채점 하위 에이전트 - 로컬 Ollama"]
    H --> G
    G --> I["학생별 결과 TXT/JSON"]
    G --> J["보충/심화 학습 가이드"]
    G --> K["반 전체 취약점 분석"]
    G --> L["결과 XLSX"]
```

## 주요 워크플로

### 1. 수업 자료 수집 및 루브릭 초안 생성

1분마다 `/data/materials/*`를 읽고, 신규 자료만 선별해 요약 후 자료를 바탕으로 서술형 문제 3개와 문항별 0~10점 루브릭 초안을 생성

1. `Poll Course Materials Folder`: 1분 간격으로 실행
2. `Read Material Files`: `/data/materials/*` 읽기
3. `Extract Material Text`: UTF-8 텍스트 추출
4. `Filter New Material Files`: 파일명, 길이, 텍스트 일부를 시그니처로 중복 처리 방지
5. `Summarize Concepts and Objectives`: Ollama로 핵심 개념과 학습 목표 요약
6. `Normalize Material Summary`: 모델 응답 정규화
7. `Generate Questions and Rubric`: 문제와 루브릭 초안 생성
8. `Prepare Rubric Draft File`: 저장할 마크다운 구성
9. `Convert Draft Markdown to File`: 파일 바이너리 변환
10. `Write Rubric Draft`: `/data/generated`에 저장
11. 생성된 루브릭을 교강사가 검토한 뒤 승인본을 `/data/approved/rubric_approved.md`로 이동하거나 복사

### 2. 서술형 답안 채점 메인 파이프라인

승인 루브릭을 폴링으로 확인하고, 학생 답안을 읽어 하위 채점 에이전트에 학생 1명씩 전달 후 결과 저장, 개인별 학습 가이드, 반 전체 분석, XLSX 결과 생성

1. 승인 루브릭 폴더를 폴링
2. `rubric_approved.md` 읽기 및 텍스트 추출
3. 승인 루브릭 변경 여부 필터링
4. `/data/answers/*.txt` 학생 답안 읽기
5. 학생별 채점 item 생성
6. `Split In Batches - One Student`로 학생 1명씩 반복
7. `Execute Grading Sub-Agent`로 하위 채점 에이전트 호출
8. 학생별 TXT/JSON 결과 파일 생성
9. `IF Score Below 70`에서 보충/심화 가이드 분기
10. 점수별 학습 가이드 생성 및 저장
11. 전체 JSON 결과를 다시 읽어 반 전체 집계
12. Ollama로 반 전체 취약점 분석 생성
13. XLSX 결과 스프레드시트 생성

### 3. 서술형 답안 채점 하위 에이전트 - 로컬 Ollama

상위 워크플로에서 `student_id`, `rubric_text`, `answer_text`를 받으면 루브릭 기준으로 답안을 채점

입력:

- `student_id`
- `rubric_text`
- `answer_text`

출력:

```json
{
  "student_id": "",
  "score": 0,
  "reasoning": "",
  "feedback": ""
}
```

1. `Receive Student Answer`: 상위 워크플로 입력을 그대로 받음
2. `Grade with Rubric JSON Mode`: Ollama `gpt-oss:latest`로 루브릭 기반 채점 실행
3. `Normalize Grade JSON`: JSON 파싱, 점수 범위 보정, 파싱 실패 시 안전한 실패 결과 생성

## Human-in-the-loop 설계

루브릭 초안 생성과 실제 채점 사이에는 교강사 승인 단계가 있습니다. 이 단계는 자동 생성된 평가 기준을 그대로 쓰지 않도록 막고, 실제 수업 목표와 평가 의도에 맞게 사람이 최종 검토

운영 규칙:

1. 에이전트가 `/data/generated`에 루브릭 초안을 생성
2. 교강사가 초안을 검토하고 수정합니다.
3. 최종 승인본을 `/data/approved/rubric_approved.md`로 이동 또는 복사
4. 채점 파이프라인은 승인 루브릭만 사용

## 공개용 JSON 파일

`public-export/workflows.public.json`에는 다음 정보 포함

- 워크플로 이름과 역할
- 활성 상태
- 트리거 방식
- 입력/출력 폴더
- 주요 노드와 내부 동작
- 워크플로 간 호출 관계
- 재연결해야 할 credential placeholder

## [데모](./demo/README.md)
