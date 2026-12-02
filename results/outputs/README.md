# outputs

2차 실행(요청 1 · 3, 2026-12-03 04:51~05:09)에서 Claude가 만든 결과물 파일이다. 캡처보다 읽기 편하도록 모아 두었다. 분석은 [04 문서](../../docs/04-main-results.md)에 있다.

- 원래 결과물은 실습 폴더의 `samples/lesson/`, 즉 강의 자료 바로 옆에 저장됐다. 이 폴더의 파일은 그 **사본**이다. 실습 폴더의 원래 파일은 그대로 두었다. 같은 폴더에 있어서 다음 실험에 섞여 들어간 상황([04 문서 5절](../../docs/04-main-results.md#5-덤-앞-실험의-결과물이-다음-실험의-자료가-됐다))을 그대로 남기기 위해서다.
- `coffee-예습요약.md`는 테스트 중에 실습 폴더에서 지운 파일이다. CLI 실행 기록에 남아 있던 Write 호출 내용으로 되살렸다.

| 폴더 | 요청 | 파일 | 만든 시각 | 규칙 준수 |
|---|---|---|---|:---:|
| 원본 (안내판 있음)<br>`my-work-practice/` | 1 예습 (2차 1번째 실행) | [coffee-예습요약.md](my-work-practice/coffee-예습요약.md) | 04:52 | O |
| 원본 (안내판 있음)<br>`my-work-practice/` | 1 예습 (2차 3번째 실행) | [coffee-예습.md](my-work-practice/coffee-예습.md) | 05:00 | O |
| 원본 (안내판 있음)<br>`my-work-practice/` | 3 퀴즈 | [coffee-퀴즈.md](my-work-practice/coffee-퀴즈.md) | 04:55 | O |
| 복사본 (안내판 없음)<br>`my-work-practice-no-guide/` | 1 예습 | [coffee-예습-요약.md](my-work-practice-no-guide/coffee-예습-요약.md) | 05:04 | X |
| 복사본 (안내판 없음)<br>`my-work-practice-no-guide/` | 3 퀴즈 ⚠️ 앞 결과물도 함께 읽음 | [coffee-문제.md](my-work-practice-no-guide/coffee-문제.md) | 05:09 | X |

내용은 모두 가상 강의 자료(`coffee.md`)를 바탕으로 만든 것이다.
