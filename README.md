# medical-lecture-script

한국인 physician-scientist가 국제 학회에서 영어로 발표할 때 쓰는 **영어 발표 대본**을 만들고, 교정하고, 번역해 주는 Claude 플러그인입니다.
A Claude plugin that generates, proofreads, and translates **English conference-lecture scripts** for non-native (Korean) medical presenters.

---

## 무엇을 하나요 / What it does

세 가지 입력 모드가 있습니다. There are three input modes:

1. **파워포인트(.pptx) 업로드 → 전체 발표 대본(Word)**
   슬라이드별로 짧고 발음하기 쉬운 문장의 대본을 만들고, 목표 시간(기본 25분)에 맞춰 분량을 조절하여 `.docx`로 생성합니다.
   *Upload a deck → get a full, slide-by-slide speaker script as a Word file, sized to your target duration.*

2. **영어 초안 → 교정**
   삭제는 취소선, 변경은 **굵게**로 표시하고, 각 수정 이유를 설명한 뒤 마지막에 clean version을 제시합니다.
   *Paste an English draft → get a marked-up correction (strikethrough for deletions, bold for changes) plus a clean version.*

3. **한글 받아쓰기 → 영어 대본**
   한글(STT 포함)을 scientific하지만 발음하기 쉬운 영어 문장으로 옮깁니다.
   *Paste Korean dictation → get a concise, pronounceable English script.*

### 공통 원칙 / Cross-cutting behaviors
- 비원어민을 위한 **짧고 쉬운 문장** / short, easy-to-pronounce sentences
- 연구·시험명·수치를 **영문 문헌으로 검증** / verifies studies & statistics against English literature
- 어려운 용어에 **발음 가이드** / pronunciation guides for hard terms
- `UC` (ulcerative colitis), `CD` (Crohn's disease) 약어 사용
- 애매하면 **되묻기** / asks for confirmation when input is ambiguous

기본 도메인은 소화기내과·염증성 장질환(IBD)이며, 다른 분야에도 사용할 수 있습니다.
The default domain is gastroenterology/IBD, but it works for other fields too.

---

## 설치 / Installation

### A. Claude Code / Cowork (마켓플레이스 방식, 권장)

이 저장소를 GitHub에 올린 뒤(아래 "GitHub에 올리기" 참고), Claude Code에서:

```
/plugin marketplace add <your-github-username>/medical-lecture-script
/plugin install medical-lecture-script@hong-medical-tools
```

### B. 수동 설치 / Manual

`plugins/medical-lecture-script/skills/medical-lecture-script/SKILL.md`를 사용하는 환경의 스킬 폴더에 복사합니다.
Copy the `SKILL.md` into your environment's skills directory (e.g. a personal `skills/` folder).

---

## GitHub에 올리기 / Publish to GitHub

이 폴더는 이미 git 저장소로 초기화되어 첫 커밋까지 완료되어 있습니다.
This folder is already a git repo with an initial commit. Create an empty repo on GitHub named `medical-lecture-script`, then:

```bash
git remote add origin https://github.com/<your-github-username>/medical-lecture-script.git
git branch -M main
git push -u origin main
```

> 참고: 저장소 생성과 push에는 본인의 GitHub 계정/인증이 필요합니다.
> Note: creating the repo and pushing require your own GitHub account and authentication.

---

## 구조 / Structure

```
medical-lecture-script/                     # repo root = marketplace
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── medical-lecture-script/             # the plugin
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── medical-lecture-script/
│               └── SKILL.md
├── README.md
├── LICENSE
└── .gitignore
```

## License

MIT — see [LICENSE](LICENSE).
