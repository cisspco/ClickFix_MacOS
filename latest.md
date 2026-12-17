# MacSync Stealer (ClickFix macOS) Snapshot — 2026-12-17 UTC

## 수집 상태
- 지정 출처 접근성: Microsoft — fetched, ThreatFox — blocked, Beelzebub — blocked
- 추가 페치 성공: 없음
- 추가 페치 차단: www.huntress.com, www.cloudsek.com, gbhackers.com, www.bitdefender.com, techcommunity.microsoft.com (threatfox.abuse.ch, beelzebub.ai 포함)
- seed: 9 / 검증: 31 (도메인) + 다수 행위 패턴 / 미검증: 15 (도메인) + 2 (IP) + 5 (해시) + 다수 서술형 항목

## 캐페인 개요
가짜 Claude Desktop/Claude Code 설치 페이지(검색광고)를 통한 ClickFix 기법으로 사용자가 터미널에 명령을 직접 붙여넣게 유도하고, 아키텍처에 맞는 악성 Mach-O를 다운로드·실행. MacSync 모듈이 Chromium계·Firefox·Safari 쿠키·프로파일을 수집해 외부로 유출. 탈취된 세션 쿠키로 기존 로그인 재사용 가능.

## 공격 체인
1. 가짜 설치 페이지 유도 (검색광고) — Google/Bing 스폰서 광고가 가짜 Claude Desktop/Claude Code 다운로드 페이지로 연결
2. 터미널 명령 복사·붙여넣기 유도 — ClickFix 대화형 안내로 zsh 명령 붙여넣기 유도
3. Mach-O 다운로드 · Gatekeeper 우회 — 아키텍처별 Mach-O 다운로드 후 `xattr -rd com.apple.quarantine` + `codesign --force --sign -`로 격리 속성 제거·애드혹 재서명
4. 지속성 (cksyncd) — `~/Library/Application Support/.com.apple.airport/cksyncd` 등 위장 경로에 바이너리 배치
5. 브라우저 정보 탈취 (MacSync) — `--user-data-dir=<...cksync...>` 지정 Chromium 실행으로 쿠키·프로파일 판독, Keychain·Safari·Firefox 데이터도 수집
6. 외부 유출 · 세션 재사용 위험 — `/tmp/sync*`·`/tmp/osalogging.zip` 스테이징 후 HTTP PUT `--data-binary`로 청크 분할 업로드, 탈취된 세션 쿠키로 기존 로그인 재사용 가능

## 공격자 인프라 — 가짜 설치/C2 (차단 대상) (31)
- aihealthring[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- cabinrentalsnc[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- chatbasedos[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- commercialroofingsd[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- dogtrainersgeorgia[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- fintelliganceai[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- homeinspectionsdelaware[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- intopython[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- lalandscapelighting[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- lumenagnet[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- marbellaresales[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- miamipcsupport[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- moldinspectiondayton[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- nailscanai[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- newjerseypetsitter[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- numericagent[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- oaklandwaterdamage[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- oklahomawarehousing[.]com — C2/유출지 (MacSync build "claude1"과 연관 언급, 미검증 서술) — verified (Microsoft, 2026-08-18)
- olympiapetemergency[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- peaecagent[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- plasmaticsystems[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- plethorawallet[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- premierrentalpurchase[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- ricewaterbeauty[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- rvieragent[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- sandiegotkd[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- secueragent[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- shiledagent[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- syracusefertilitycenter[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- vastbets[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)
- wvaeagent[.]com — C2/유출지 — verified (Microsoft, 2026-08-18)

### 미검증 후보 도메인 (차단 금지, 참고용 — 15)
agenticsora[.]com, arkypc[.]com, claude-desk-code[.]com, cladesktop-apps[.]com, cladesktop.gitlab[.]io, focusgroovy[.]com, houstongaragedoorinstallers[.]com, jacksonvillemma[.]com, lake-90[.]com, malwareaudit[.]com, profitnow[.]io, slack.apple03cloudstore[.]com, streamyard.appstore.com[.]mx, toria[.]app, warpcast[.]asia — ⚠️ (미검증)

### 미검증 후보 IP (차단 금지, 참고용 — 2)
193.29.224[.]151, 45.94.47[.]204 — ⚠️ (미검증)

## 파일 해시 (5, 전부 미검증)
### SHA-256
- 173ff5ede7c28163ceaa9440de8a02cef26295f8be06b6b0f90b0a4284471bc2 — Mach-O 페이로드 "devupdatesuite-helper" (MacSync 추정) — ⚠️ (미검증)
- 1abf943e97356e07bde23663da544e7c106afc19827a2106361a52035737de43 — 트로이목마화된 Ledger Live 앱 (크립토 지갑) — ⚠️ (미검증)
- 2728a7d444cd65550f652a8c66eaced0fe6d0389161f86393ab73da8f446a362 — Stage 2 zsh 로더 (MacSync, 추정) — ⚠️ (미검증)
- b591bfbab57cc69ce985fbc426002ef00826605257de0547f20ebcfecc3724c2 — DMG 설치 이미지 (MacSync 추정) — ⚠️ (미검증)
- bd348a40261aa2d95566ccdc4e6f304ff25aa97d34e5c713c77c937583ad04f0 — MacSync Stealer v1.1.2 드로퍼 (build tag "claude1") — ⚠️ (미검증)

## 호스트 IOC · 행위 (누적)
전체 목록은 `host-iocs.md` 참조 (경로, 명령, C2 URI 패턴, 다수의 미검증 캠페인 서술 포함, 누적 280줄 이상).

## 이번 실행 변경사항
- 신규 인프라: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 폐기(sinkhole/takedown): 없음
- 신규 보고서: 없음 — Microsoft 원문 재확인만 성공(검증 도메인 31건·행동 패턴 100% 동일, 63일 연속 안정). ThreatFox·Beelzebub은 63일 연속 차단. 신규로 시도한 Huntress("Fake Claude Install Guide Leads to MacSync Stealer and RAT"), CloudSek("MacSync Stealer SEO poisoning and ClickFix based macOS malware delivery chain"), GBHackers("MacSync Stealer uses 30 rotating domains"), Bitdefender("Windows and macOS Malware Spreads via Fake Claude Code Google Ads"), Microsoft TechCommunity("Hunting Infostealers - macOS Threats") 5건 모두 DNS 조회 실패(프록시 차단)로 원문 미확보. WebSearch 5건에서도 기존에 이미 기록된 재보도(Jamf CloudSyncD, Netskope AppleScript stealer, Sophos ChatGPT/Codex 유인, Cato Networks AMOS 중첩 등 — 모두 본 캠페인과 다른 패밀리/유인)만 재확인됨 — 조용한 날.

## 대응 권고 (참고 — 고정 내용, 자문 내용이 바뀔 때만 갱신)
- 감염 의심 단말 네트워크 격리
- 브라우저 종료 후 서버측 세션·토큰 강제 무효화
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
(없음 — verified IP 없음)
```

## 출처
- [Hunting MacSync Stealer infrastructure through behavioral pivots](https://www.microsoft.com/en-us/security/blog/2026/08/18/hunting-macsync-stealer-infrastructure-through-behavioral-pivots/) — 2026-08-18 — fetched
- [ThreatFox IOC 1893641](https://threatfox.abuse.ch/ioc/1893641/) — 날짜 불명 — blocked
- [Beelzebub blog — MacSync Stealer fake Claude Code Google ads](https://beelzebub.ai/blog/macsync-stealer-fake-claude-code-google-ads/) — 날짜 불명 — blocked
- FSEC(금융보안원) 2026-09 보안 권고 — 2026-09 — seed(advisory)
