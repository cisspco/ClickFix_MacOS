# MacSync Stealer (ClickFix macOS) Snapshot — 2026-12-29 UTC

## 수집 상태
- 지정 출처 접근성: Microsoft — fetched, ThreatFox — blocked (DNS 조회 실패), Beelzebub — blocked (DNS 조회 실패)
- 추가 페치 성공: 없음
- 추가 페치 차단: techcommunity.microsoft.com (`/blog/microsoftsecurityexperts/hunting-infostealers---macos-threats/4494435` — 신규 시도), gbhackers.com (`/macsync-stealer-uses-30-rotating-domains/amp/` — 신규 시도), socprime.com (`/active-threats/macsync-stealer-uses-rotating-c2-infrastructure/` — 신규 시도)
- seed: 다수(호스트 IOC/행위) / 검증: 31 도메인 + 다수 URI/HTTP 패턴 / 미검증: 15 도메인 · 2 IP · 5 해시

## 캠페인 개요
가짜 Claude Desktop/Claude Code 설치 페이지(검색광고)를 통한 ClickFix 기법으로 사용자가 터미널에 명령을 직접 붙여넣게 유도하고, 아키텍처에 맞는 악성 Mach-O를 다운로드·실행. MacSync 모듈이 Chromium계·Firefox·Safari 쿠키·프로파일을 수집해 외부로 유출. 탈취된 세션 쿠키로 기존 로그인 재사용 가능.

## 공격 체인
1. 가짜 설치 페이지 유도 (검색광고) — Google 등 검색광고를 통해 가짜 Claude Desktop/Claude Code 설치 페이지로 유도
2. 터미널 명령 복사·붙여넣기 유도 — ClickFix 기법(T1204.004)으로 피해자가 직접 터미널에 명령 붙여넣기
3. Mach-O 다운로드 · Gatekeeper 우회 — 아키텍처에 맞는 Mach-O 바이너리 다운로드, `xattr -rd com.apple.quarantine` + `codesign --force --sign -`로 격리 속성 제거 후 애드혹 재서명
4. 지속성 (cksyncd) — `~/Library/Application Support/.com.apple.airport/cksyncd` 등 위장 경로에 배치
5. 브라우저 정보 탈취 (MacSync) — `--user-data-dir=<...cksync...>` Chromium 프로파일로 쿠키·세션 판독, Firefox·Safari 데이터도 수집
6. 외부 유출 · 세션 재사용 위험 — `/gate?buildtxd=` 경로로 PUT `--data-binary` 청크 업로드(`upload_id`/`chunk_index`/`total_chunks`), 탈취된 세션 쿠키로 기존 로그인 재사용 가능

## 공격자 인프라 — 가짜 설치/C2 (차단 대상) (31)
- aihealthring[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- cabinrentalsnc[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- chatbasedos[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- commercialroofingsd[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- dogtrainersgeorgia[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- fintelliganceai[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- homeinspectionsdelaware[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- intopython[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- lalandscapelighting[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- lumenagnet[.]com — C2/exfil — verified (Microsoft, 2026-08-18; GBHackers 재인용)
- marbellaresales[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- miamipcsupport[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- moldinspectiondayton[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- nailscanai[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- newjerseypetsitter[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- numericagent[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- oaklandwaterdamage[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- oklahomawarehousing[.]com — C2/exfil, "claude1" 빌드 연관 서술(미검증) — verified (Microsoft, 2026-08-18)
- olympiapetemergency[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- peaecagent[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- plasmaticsystems[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- plethorawallet[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- premierrentalpurchase[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- ricewaterbeauty[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- rvieragent[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- sandiegotkd[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- secueragent[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- shiledagent[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- syracusefertilitycenter[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- vastbets[.]com — C2/exfil — verified (Microsoft, 2026-08-18)
- wvaeagent[.]com — C2/exfil — verified (Microsoft, 2026-08-18)

## 공격자 인프라 후보 — 미검증 (차단 금지) (15)
- agenticsora[.]com, arkypc[.]com, claude-desk-code[.]com, cladesktop-apps[.]com, cladesktop.gitlab[.]io, focusgroovy[.]com, houstongaragedoorinstallers[.]com, jacksonvillemma[.]com, lake-90[.]com, malwareaudit[.]com, profitnow[.]io, slack.apple03cloudstore[.]com, streamyard.appstore.com[.]mx, toria[.]app, warpcast[.]asia — ⚠️ (미검증, 상세는 `host-iocs.md` 참조)

## IP (미검증, 차단 금지) (2)
- 193.29.224[.]151, 45.94.47[.]204 — ⚠️ (미검증)

## 파일 해시 (5)
### SHA-256
- 173ff5ede7c28163ceaa9440de8a02cef26295f8be06b6b0f90b0a4284471bc2 — Mach-O 페이로드 "devupdatesuite-helper"(MacSync 추정) — unverified
- 1abf943e97356e07bde23663da544e7c106afc19827a2106361a52035737de43 — 트로이목마화 Ledger Live 앱(크립토 지갑) — unverified
- 2728a7d444cd65550f652a8c66eaced0fe6d0389161f86393ab73da8f446a362 — Stage 2 zsh 로더(MacSync 추정) — unverified
- b591bfbab57cc69ce985fbc426002ef00826605257de0547f20ebcfecc3724c2 — DMG 설치 이미지(MacSync 추정) — unverified
- bd348a40261aa2d95566ccdc4e6f304ff25aa97d34e5c713c77c937583ad04f0 — MacSync Stealer v1.1.2 드로퍼(빌드 태그 "claude1") — unverified

## 호스트 IOC · 행위 (누적)
- `~/Library/Application Support/.com.apple.airport/` 등 경로, `xattr -rd com.apple.quarantine`, `codesign --force --sign -`, `open -g -j -n -a --args`, `--user-data-dir=<...cksync...>`, `/tmp/sync*`, `/tmp/osalogging.zip`, `/curl/`·`/dynamic?txd=`·`/gate?buildtxd=` URI 패턴, PUT `--data-binary` 업로드, `api-key` 헤더(4개 확인된 C2 도메인에서 공유, 빌드 토큰은 배포마다 회전) 등 — 상세는 `host-iocs.md` 참조 (seed/verified 혼합, 누적)

## 이번 실행 변경사항
- 신규 인프라: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 폐기(sinkhole/takedown): 없음
- 신규 보고서: 없음 — Microsoft 1차 출처 재페치 성공, 기존 검증 도메인 31건 및 URI/HTTP 패턴(`/curl/`, `/dynamic?txd=`, `/gate?buildtxd=`, PUT `--data-binary`, `-kfsSL`, `-k -s --max-time 30`, `-w %{http_code}`, `api-key` 헤더, macOS User-Agent, `upload_id`/`chunk_index`/`total_chunks`, 스테이징 `/tmp/sync*`·`/tmp/osalogging.zip`, osascript/zsh/base64/gunzip/cp/rm/mkdir/killall 실행 체인) 100% 동일(74일 연속 안정). ThreatFox·Beelzebub은 74일 연속 DNS 조회 실패(차단). 신규 시도한 techcommunity.microsoft.com, gbhackers.com, socprime.com 3건 모두 DNS 조회 실패(차단) — 접근 가능했다면 GBHackers의 "30+ 회전 도메인" 상세 목록과 SOC Prime의 C2 인프라 상세를 검증 승격 후보로 조사할 계획이었으나 불가. WebSearch 5건(MacSync IOC 12월, ClickFix 가짜 Claude 설치, Mach-O 구글광고, cksyncd 지속성, 세션쿠키 탈취)에서도 기존 기록(Huntress MacSync Stealer/RAT, CISecurity SLTT, GBHackers 30+ 회전 도메인·Finder 위장 LaunchAgent/.zshrc/Git hooks 지속성, SOC Prime 회전 C2, Kaspersky 신버전, Rapid7/Bitdefender/CloudSek/Trend Micro/Malwarebytes/Ahnlab/Notebookcheck/Seqrite/CERT.az 가짜 Claude 설치 페이지 재인용, BleepingComputer "Bing ads→SectopRAT"(Windows측 추정, 별개 패밀리), Gen Digital claude.ai 자체 호스팅 가이드·SectopRAT, csoonline.com 세션 탈취 재인용, Jamf CloudSyncD(가짜 Zoom, 무관)·Netskope AppleScript/AmnesiaStealer(무관 패밀리), Sophos ChatGPT Atlas 유인 3캠페인·Cato Networks 가짜 OpenAI Codex(별개 사칭 대상, AMOS 중첩), Push Security AcSig 툴킷(별개 사칭 대상))의 재인용만 확인 — 본 캠페인(가짜 Claude 설치 + MacSync)에 새로 귀속되는 도메인·IP·해시 없음 — 조용한 날(quiet day), 74일 연속 안정.

## 대응 권고 (참고 — 고정 내용, 자문 내용이 바뀔 때만 갱신)
- 감염 의심 단말 네트워크 격리
- 브라우저 종료 후 서버측 세션·토큰 강제 무효화 (비밀번호 변경/MFA 활성화만으로는 이미 탈취된 세션 쿠키가 무효화되지 않음)
- 비밀번호 재설정, 필요 시 OAuth 토큰·앱 비밀번호 폐기
- 최근 로그인 기록에서 비정상 IP·지역·기기 접속 점검

## 차단 운영 포맷 (복붙용)

### Domain blocklist (un-defanged, one per line — attacker infrastructure only)
```
aihealthring.com
cabinrentalsnc.com
chatbasedos.com
commercialroofingsd.com
dogtrainersgeorgia.com
fintelliganceai.com
homeinspectionsdelaware.com
intopython.com
lalandscapelighting.com
lumenagnet.com
marbellaresales.com
miamipcsupport.com
moldinspectiondayton.com
nailscanai.com
newjerseypetsitter.com
numericagent.com
oaklandwaterdamage.com
oklahomawarehousing.com
olympiapetemergency.com
peaecagent.com
plasmaticsystems.com
plethorawallet.com
premierrentalpurchase.com
ricewaterbeauty.com
rvieragent.com
sandiegotkd.com
secueragent.com
shiledagent.com
syracusefertilitycenter.com
vastbets.com
wvaeagent.com
```

### IP blocklist (un-defanged, one per line)
```
(없음)
```

## 출처
- [Hunting MacSync Stealer Infrastructure Through Behavioral Pivots](https://www.microsoft.com/en-us/security/blog/2026/08/18/hunting-macsync-stealer-infrastructure-through-behavioral-pivots/) — 2026-08-18 — fetched
- [ThreatFox IOC 1893641](https://threatfox.abuse.ch/ioc/1893641/) — — blocked (DNS 조회 실패)
- [Beelzebub: MacSync Stealer fake Claude Code Google Ads](https://beelzebub.ai/blog/macsync-stealer-fake-claude-code-google-ads/) — — blocked (DNS 조회 실패)
- Microsoft TechCommunity: Hunting Infostealers - macOS Threats (blog/microsoftsecurityexperts/hunting-infostealers---macos-threats/4494435) — — blocked (DNS 조회 실패)
- GBHackers: MacSync Stealer Uses 30+ Rotating Domains — — blocked (DNS 조회 실패)
- SOC Prime: MacSync Stealer Uses Rotating C2 Infrastructure — — blocked (DNS 조회 실패)
- Huntress: Fake Claude Install Guide Leads to MacSync Stealer and RAT (blog/macsync-stealer-rat-reverse-engineering) — — blocked (DNS 조회 실패)
- CIS: MacSync Stealer Campaign Impacting U.S. SLTT macOS Users — — blocked (DNS 조회 실패)
- CSOonline: New macOS malware turns stolen browsers into attacker-controlled sessions — — blocked (DNS 조회 실패)
- Kaspersky: ClickFix on macOS (blog/macos-clickfix-attack) — — blocked (DNS 조회 실패)
- The Register: macOS ClickFix attacks deliver AppleScript (2026-04-21) — — blocked (DNS 조회 실패)
- FSEC(금융보안원) 2026-09 보안 권고 — 2026-09 — seed(advisory)
