# 오픈소스 소프트웨어 · 이슈에서 병합까지

팀원이 올린 이슈를 받아 코드를 고치고 Pull Request로 병합하는 과정을 연습한 오픈소스 소프트웨어 수업 저장소입니다. 예제로 쓴 작품은 고급자료구조 수업을 드라마로 각색한 〈고급자료구조에서 살아남기〉이고, 프로그램을 실행하면 작품 제목이 출력됩니다.

```text
$ python src/main.py
고급자료구조에서 살아남기
```

`Python` · `Git` · `GitHub Issues / Pull Request`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2025년 9월 18일 ~ 11월 6일 (원본 저장소 커밋 기준) |
| 형태 | 수업 협업 실습, 팀원 저장소를 포크해 진행 |
| 맡은 부분 | 이슈 #3 처리와 Pull Request #4 |

## 주요 내용

| 단계 | 연습한 것 |
| --- | --- |
| 이슈 | 버그([#1](https://github.com/Dicaf25/2025OSSW/issues/1))와 수정 요청([#3](https://github.com/Dicaf25/2025OSSW/issues/3))을 이슈로 남기기 |
| 브랜치·병합 | 기능 브랜치를 만들어 Pull Request로 병합하기 ([#2](https://github.com/Dicaf25/2025OSSW/pull/2)), 3-way merge |
| 되돌리기 | `revert`로 커밋을 되돌리고 `tests/`에 결과 기록 |
| 이슈 연결 | 커밋 메시지의 `Fixes #3`로 이슈와 변경을 연결 |

## 내가 한 일

팀원이 연 [이슈 #3](https://github.com/Dicaf25/2025OSSW/issues/3)은 `src/main.py`에 드라마 이름을 쓰고, `README.md`에 드라마 내용을 한 문장으로 요약해 달라는 요청이었습니다.

1. 포크에서 두 파일을 고치고 커밋 메시지에 `Fixes #3`을 달았습니다. [커밋 d5fd970](https://github.com/unknownamed/2025OSSW/commit/d5fd9703e22f791e2f1da75c73d8a3c3b17c5fea)
2. 원본 저장소에 [Pull Request #4](https://github.com/Dicaf25/2025OSSW/pull/4)를 올렸고, 원본 저장소 주인이 병합했습니다. 변경 파일은 2개입니다.
3. 병합된 `src/main.py`에는 제목이 일반 텍스트로 들어가 있어 실행하면 `SyntaxError`가 납니다. 이 저장소에서는 `print()`로 감싸 제목 한 줄이 출력되도록 고쳤습니다. [`src/main.py`](src/main.py)

## 실행 방법

별도 패키지 없이 저장소 루트에서 실행합니다. Python 3.15.2에서 위 출력이 나오는 것을 확인했습니다.

```sh
python src/main.py
```

## 구조

```text
.
├── src/
│   ├── main.py          # 드라마 제목을 출력
│   └── ai_support.py    # AI 기능 브랜치(PR #2)에서 추가된 예제
├── tests/               # revert 실습 결과 파일
├── README.md
└── README.txt
```

## 참고

- [팀 원본 저장소](https://github.com/Dicaf25/2025OSSW)
- [기존 팀 README](https://github.com/unknownamed/2025OSSW/blob/d5fd9703e22f791e2f1da75c73d8a3c3b17c5fea/README.md)
