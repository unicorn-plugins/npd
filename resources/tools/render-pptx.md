# render-pptx


- [render-pptx](#render-pptx)
  - [기본 정보](#기본-정보)
  - [설치 정보](#설치-정보)
  - [명령어](#명령어)
  - [동작](#동작)
  - [사용 예시](#사용-예시)

---

## 기본 정보

| 항목 | 값 |
|------|---|
| 도구명 | render-pptx |
| 카테고리 | 커스텀 앱 |
| 설명 | PPTX 슬라이드를 PDF와 PNG로 렌더링하는 미리보기 도구 (LibreOffice headless + PyMuPDF) |
| 소스 경로 | `resources/tools/customs/general/render-pptx.py` |

> PowerPoint COM 자동화는 사용자가 열어 둔 창과 섞여 크래시를 일으키므로 사용하지 않음.

[Top](#render-pptx)

---

## 설치 정보

| 항목 | 값 |
|------|---|
| 설치 방법 | 소스 파일 포함 (의존성 설치 필요) |
| 의존성 설치 | LibreOffice: `winget install TheDocumentFoundation.LibreOffice`, `pip install pymupdf` |
| 검증 명령 | `python tools/render-pptx.py --help` |
| 필수 여부 | 선택 (PPT 작성 시 필요) |

[Top](#render-pptx)

---

## 명령어

```bash
python tools/render-pptx.py {덱}.pptx [--out 출력폴더] [--width 1600]
```

| 인자 | 필수 | 설명 | 기본값 |
|------|:----:|------|--------|
| `deck` | 필수 | 렌더링할 .pptx 경로 | - |
| `--out` | 선택 | 출력 폴더 | `{파일명}-preview` |
| `--width` | 선택 | PNG 가로 픽셀 | 1600 |

[Top](#render-pptx)

---

## 동작

- LibreOffice를 전용 임시 프로필로 실행해 PDF 생성 (변환 제한 시간 180초)
- PyMuPDF로 PDF 각 페이지를 `slide-{N}.png`로 저장

[Top](#render-pptx)

---

## 사용 예시

```bash
python tools/render-pptx.py deck.pptx --out preview
```

```
preview/
├── deck.pdf
├── slide-1.png
└── slide-2.png
```

[Top](#render-pptx)
