# TSID-Generator

정수형 타입 기반 TSID 생성 + TSID 값으로 ISO 8601 날짜를 표시하는 간단한 웹 앱입니다.

## 기능
- TSID 생성 (UInt64 / Int64 / String 출력)
- TSID 입력 시 ISO 8601 날짜 변환
- Int64 음수 입력 시 UInt64로 자동 역변환 후 해석

## TSID 구조
- 64-bit
- 상위 42-bit: `2020-01-01T00:00:00Z` 기준 밀리초 타임스탬프
- 하위 22-bit: 랜덤 값

## 로컬 실행
```bash
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080
```

## GitHub Pages 배포
이 저장소에는 GitHub Actions 기반 Pages 배포 워크플로가 포함되어 있습니다.
main 브랜치에 push 하면 자동으로 배포됩니다.
