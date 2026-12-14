# 휴일 데이터

Raseum 앱의 현금흐름 달력이 휴일을 표시하는 데 쓰는 자료입니다. 앱은 켤 때 고른 나라의 파일 하나를 받습니다.

파일은 나라 코드(ISO 3166-1) 하나에 하나이고, 모양은 `{ "2026": { "2026-01-01": ["1월 1일"] } }` 입니다.
연도 키가 없는 해는 아직 정보가 없다는 뜻입니다.

| 나라 | 출처 | 라이선스 |
|---|---|---|
| 대한민국 (`KR.json`) | 우주항공청 월력요항을 가공한 [holidays-kr](https://github.com/hyunbinseo/holidays-kr) (© 2023 Hyunbin Seo) | MIT — [LICENSE-holidays-kr](LICENSE-holidays-kr) |
| 그 밖의 나라 | [python-holidays](https://github.com/vacanza/holidays) 0.110 으로 계산한 전국 공휴일 · 은행 휴일 (© Vacanza Team and individual contributors) | MIT — [LICENSE-python-holidays](LICENSE-python-holidays) |
