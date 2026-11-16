# rail/ — 이달에 피는 꽃 줄 사전 생성 사진 (백로그 41-5b)

- `photos.json`: 종별 사진 파일명·작성자·출처·**라이선스 이름과 링크**·원본 링크·확인일, 그리고 대표 검수에서 제외한 종(`exclude`). 줄(`plant-guide.js`)이 이 파일만 읽는다.
- `img/*.jpg`: 원본을 **480×360(4:3)으로 줄이고 잘라 낸 사본**(변경 표시: 카드 아래 「사진 출처·라이선스」 목록에 「크기 조정·잘라냄」). 원본의 라이선스(CC BY·CC BY-SA 등)를 그대로 따른다 — BY-SA 사진의 사본도 같은 라이선스.
- 허용 라이선스만: CC0 · CC BY · CC BY-SA · 공공누리 제1유형 · 퍼블릭 도메인 · 국립수목원 표준식물목록(공공데이터포털 이용허락범위 「제한 없음」). NC · ND · 무표기 · GFDL 제외.
- 재생성: `python3 tools/plant-guide-rail-build.py --build --reject "<제외 종>"` (프록시 키는 로컬 `.dev.vars` 에서 메모리로만 읽는다 — 키는 어디에도 쓰지 않는다).
- **삭제 요청이 오면**: 해당 종을 `photos.json` 의 `photos` 에서 빼고(`exclude` 에 추가) `img/` 의 파일을 지운 뒤 배포 — 한 번의 커밋으로 내릴 수 있다.
- 검수: 대표 최종 확인 10-05(제외 30종 반영).

## 제외 기록
- 2026-10-06 **용담(Gentiana scabra) 사진 제외**: Commons 메타데이터의 작성자 칸이 `~~`(업로드 때 서명 물결표가 그대로 남은 것)라 CC BY-SA 의 작성자 표기를 할 수 없고, 원본 파일 설명(de.wikipedia 이전, 작성자 Olbertz, 라이선스 GFDL 재라이선스 표기)이 허용 정책(GFDL 제외)과 맞지 않을 수 있어 정책에 따라 제외. `exclude` 맵에 올려 줄에서도 건너뛴다.
- 2026-10-06 **가는오이풀(Sanguisorba minor)·맥문아재비(Ophiopogon jaburan) 사진 제외**(작성자 Kurt Stüber, 원문 `{{GFDL|migration=relicense}}` 단독 — Commons 는 CC BY-SA 3.0 으로 표시하나 「GFDL 제외」 정책과 충돌할 여지가 있어 보수적으로 제외, 총괄 결정).
- 2026-11-16 **품종 사진 7종 → 같은 종(원종) 사진으로 교체**(대표 지시): 진달래·해당화·동백나무·앵초·귀룽나무·산호수·팔손이. 기존은 국립수목원 표준식물목록의 재배 품종 사진(예: 'Cornell Pink'·'Alba'·'Grand Prix'·'Mikado'·'Colorata'·'Variegata')이라 종 대표성이 낮았다. 새 사진은 Wikimedia Commons(CC0·CC BY·CC BY-SA, 원문 템플릿 확인 — 팔손이 BotGardBln 사진은 `{{GFDL|migration=relicense}}` 단독이라 제외하고 다른 사진 사용). 키(학명)는 그대로, 파일은 `-v2`(캐시 회피), 옛 `-v1` 삭제. 월별 줄 종 수는 교체 전후 동일(3월 8·4~10월 10·11월 4).

## 라이선스 제외 기준 (명문화, 2026-10-06 총괄)
- **Commons 원문(파일 설명 위키텍스트)이 GFDL 단독(재라이선스 `migration=relicense` 포함)이면 제외, GFDL + CC 다중 라이선스(CC 선택 가능)면 허용.** API 의 「LicenseShortName」만 보지 말고 원문 템플릿을 확인한다.
- 작성자 칸이 `~~`·빈칸 등 비정상이면 CC 작성자 표기가 불가능하므로 제외(원 작성자를 파일 이력에서 확실히 확인할 수 있을 때만 정정해 사용).
- 허용: CC0, CC BY, CC BY-SA, 공공누리 제1유형, Public domain, 국립수목원 표준식물목록. 제외: NC/ND/GFDL 단독/라이선스 불명.

## 카드 사진 사전 색인 (2026-10-12, 총괄 승인)
- `cp/00~63.json`: 학명(소문자) djb2 해시 %64 로 나눈 조각 파일. 항목 `['n',파일]` 국립수목원 작은 사진 · `['h',파일,라이선스,작가,출처(w·i·g),참조]` 자체 보관 사진(위키 공용·iNaturalist·GBIF) · `['x',위키확인,iNat확인,GBIF확인]` 허용 사진이 없다고 사전 확인(해당 소스 조회 생략, 모두 확인되면 안내 아이콘 즉시). 없는 종은 기존 외부 조회로 폴백. JS: plant-guide.js `pCpGet/pCpEntry/pLocalCardPhoto`.
- `thumb/*.webp`: 320×240 작은 사진(**축소·크롭 변형**). `-t1`=국립수목원 표준식물목록 이미지(이용허락 제한 없음, 공공데이터포털 15116414), `-t2`=위키 공용·iNaturalist·GBIF(CC0·CC BY·CC BY-SA·Public domain·KOGL 1유형, 내려받을 때 라이선스 재확인).
- 기록(화면은 읽지 않음): `thumbs-prov.json`(수목원 레코드·원본 주소), `cp-host-prov.json`(자체 보관 원본 주소·이미지 주소·작가·라이선스·내려받은 시각), `cp-prov.json`(조각 출처 요약), `thumbs-excluded.json`·`cp-host-excluded.json`(제외 종·사유: 품종·키워드·삽화·도판·표본·재확인 불일치).
- 제외 기준: ND·NC·GFDL 단독·「Copyrighted free use」·품종 따옴표·교잡(×)·외형 키워드·식물 삽화/도판/표본 스캔. 대표성 낮은 손 든 사진은 같은 종의 다른 허용 사진으로 교체(`alt`).
- iNaturalist·GBIF 유래 사진을 끄려면 임베드에서 도감 스크립트 로드 전에 `window.PG_CARD_USE_INAT_GBIF=false`.
- 재생성: scratchpad 생성 스크립트(cp_build·cp_inat·cp_gbif·cp_host·cp_alt·cp_shards)는 근거 문서 `근거/10-17-릴리스-구성-카드사진-사전색인-2026-10-11.md` 참조. 삭제 요청이 오면 해당 종 파일을 지우고 prov 에 제외 기록 후 조각 재생성·배포.

## 목록 전용 작은 사진·평균색 (2026-10-12 밤, 카드 섬네일 확정안 ②③④)
- `thumb/*-s.webp`: 160×120 WebP(품질 58, 평균 약 4.3KB, 3,771장 합계 약 16MB) — 목록 카드 전용. 기존 320×240 파일(`-t1`·`-t2`)에서 축소 변환(출처·이용허락·원본 주소는 그 파일의 prov 를 그대로 상속, 새 내려받기 없음). 파일명은 원본 파일명의 `.webp` 앞에 `-s` 를 붙인다.
- 조각 항목에 **사진 평균색**(8×6 평균, 6자리 16진수)을 마지막 값으로 추가: `['n',파일,색]` · `['h',파일,라이선스,작가,출처,참조,색]`. 조각 합계 크기 증가는 커밋 기록 참조(약 +수십 KB). 클라이언트(구현 예정): 색을 카드 바탕으로 즉시 칠하고, 연결이 빠르면 `-s` 사진을 페이드인, 느린 연결·데이터 절약이면 글자·색 섬네일만(`navigator.connection.saveData`·`effectiveType`).
- 2026-11-10 **줄 사진 학명 불일치 5종 교체 + 1종 제외(대표 지시)**: 원본 파일명 학명이 다른 종이던 사진을 같은 종 사진으로 교체(파일은 `-v2`, 옛 `-v1` 삭제, 키는 도감 목록 학명 그대로 유지). 찔레꽃(`rosa`: 장미 품종 'Oklahoma' → Rosa multiflora, Kenraiz CC BY-SA 4.0) · 뱀무(큰뱀무 → Geum japonicum, Qwert1234 CC BY-SA 3.0) · 가침박달(Exochorda racemosa → E. racemosa subsp. serratifolia, Tamaravn1973 CC BY-SA 4.0) · 백서향(서향 사진 → Daphne kiusiana, Alpsdake CC BY-SA 4.0) · 노루귀(국립수목원 원본 파일명 Hepatica nobilis=유럽 종 이름 → Hepatica asiatica, Alpsdake 퍼블릭 도메인). **제주상사화(`lycoris`)는 Lycoris aurea 사진이라 제외**(Lycoris chejuensis 의 허용 라이선스 사진을 못 찾음) → `exclude` 에 올려 8월 줄에서 금강초롱꽃이 대신 들어간다. 원문 라이선스(템플릿)·작성자 확인, GFDL·NC·ND 없음.
- 2026-11-16 11-10 배포(85e0531)가 GitHub Pages deploy 단계 타임아웃(#156)으로 반영되지 않아 같은 내용으로 재배포(본 줄만 추가). 라이브는 그동안 옛 상태로 일관.
