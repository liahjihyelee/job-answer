# 직업해답 (Job Answer)

사주(四柱) 만세력으로 여덟 글자를 계산하고, 12개의 직업 유형 중 하나로 읽어
커리어 해답을 쓰는 웹 서비스입니다.

- 라이브: https://liahjihyelee.github.io/job-answer/
- 계산: 한국천문연구원 24절기 값 기반 만세력 엔진(1930~2040 음력 변환 포함), 진태양시 보정
- 해석: Cloudflare Worker `job-answer-llm` → Gemini
  (`gemini-3.1-flash-lite` 로 카드·무료 진단·1장, `gemini-3-flash-preview` 로 2~4장)
- 화면: 단일 `index.html` + `assets/` (외부 프레임워크 없음)

## 구성

```
index.html      빌드 산출물 (build/job-answer/build.py)
assets/         유형 캐릭터 12종 (webp)
```

`index.html` 은 `build/job-answer/`(소스)에서 생성합니다. 직접 고치지 마세요.

## 안내

이 리포트는 만세력 계산과 명리 원칙에 따른 참고 자료이며, 미래를 확정하지 않습니다.
의료·법률·투자 판단의 근거로 쓸 수 없습니다.
