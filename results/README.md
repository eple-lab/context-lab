# results

캡처와 실행 기록을 모으는 폴더다. README와 docs의 표 · 그림은 이 폴더의 파일을 가리킨다.

```text
results/
├── README.md        ← 이 파일
├── captures/        ← 화면 캡처 (PNG)
├── outputs/         ← 실습에서 Claude가 만든 결과물 사본 (Markdown)
└── logs/            ← 요청별 기록 (Markdown)
    └── raw/         ← CLI 원문 로그. 개인 경로가 섞일 수 있어 git에 올리지 않음(.gitignore)
```

## 캡처 이름 규칙

`(문서 번호)-(순번)-(내용).png`

| 예시 | 뜻 |
|---|---|
| `01-01-try1-context-all.png` | 01 문서의 첫 번째 캡처, 시도 1 폴더의 `/context all` |
| `04-03-guide-req2-ctrl-o.png` | 04 문서, 안내판 있음 · 요청 2의 `Ctrl+O` 화면 |
| `05-01-lab-side-by-side.png` | 05 문서, 랩 화면 왼쪽 · 오른쪽 비교 |

캡처를 넣기 전에 [보안 체크리스트](../docs/security-checklist.md)를 확인한다.
