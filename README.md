# 용강중 교사 업무 도우미 · 원격 정지 스위치

도우미 앱이 5분마다 이 저장소의 `kill_switch.json`을 읽습니다.

- 평소: `{"disabled": []}`
- 나이스 복무 **상신만** 멈추기: `{"disabled": ["bokmu_submit"]}`
- 나이스 복무 기능 전체 멈추기: `{"disabled": ["bokmu", "bokmu_submit"]}`
- 모든 자동 기능 멈추기: `{"disabled": ["all"]}`

GitHub 웹에서 파일을 고쳐 저장(Commit)하면 몇 분 안에 모든 PC에 반영됩니다.
이 파일을 지우거나 JSON 형식을 깨뜨리면 12시간 뒤부터 상신이 막힙니다(안전 장치).
