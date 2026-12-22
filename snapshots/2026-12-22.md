# MacSync Stealer (ClickFix macOS) Snapshot — 2026-12-22 UTC

## 수집 상태
- 지정 출처 접근성: Microsoft — fetched, ThreatFox — blocked, Beelzebub — blocked
- 추가 페치 성공: 없음
- 추가 페치 차단: www.huntress.com, gbhackers.com, www.cloudsek.com, www.cisecurity.org, techcommunity.microsoft.com (모두 DNS 조회 실패 — 전부 기존에 이미 차단 이력이 있던 도메인이라 신규 차단 도메인 목록 추가 없음)
- seed: 다수(파일경로 4 + 명령/행위 4) / 검증: 도메인 31 + 호스트/네트워크 패턴 다수 / 미검증: 도메인 15 + IP 2 + 해시 5 + 다수의 맥락 서술

## 캐페인 개요
가짜 Claude Desktop/Claude Code 설치 페이지(검색광고)를 통한 ClickFix 기법으로 사용자가 터미널에 명령을 직접 붙여넣게 유도하고, 아키텍처에 맞는 악성 Mach-O를 다운로드·실행. MacSync 모듈이 Chromium계·Firefox·Safari 쿠키·프로파일을 수집해 외부로 유출. 탈취된 세션 쿠키로 기존 로그인 재사용 가능.

## 공격 체인
1. 가짜 설치 페이지 유도 (검색광고) — Google/Bing 스폰서 광고가 가짜 Claude Desktop/Claude Code 다운로드 페이지로 유도 (seed; "claude-desk-code[.]com" 등은 미검증)
2. 터미널 명령 복사·붙여넣기 유도 — 정식 설치 명령처럼 보이나 "복사" 버튼이 악성 명령을 클립보드에 주입하는 사례 포함 (미검증 세부사항, T1204.004)
3. Mach-O 다운로드 · Gatekeeper 우회 — `xattr -rd com.apple.quarantine` → `codesign --force --sign -` 애드혹 재서명 (seed)
4. 지속성 (cksyncd) — `~/Library/Application Support/.com.apple.airport/cksyncd` 등 (seed; Finder 위장 LaunchAgent·`.zshrc`·Git hooks는 출처 불명확으로 미채택)
5. 브라우저 정보 탈취 (MacSync) — Chromium계 `--user-data-dir=<...cksync...>` 프로파일 판독, Firefox·Safari 포함 (seed)
6. 외부 유출 · 세션 재사용 위험 — `/curl/`, `/dynamic?txd=`, `/gate?buildtxd=` URI 패턴 + PUT `--data-binary` + `api-key` 헤더로 청크 업로드, 스테이징 `/tmp/sync*`·`/tmp/osalogging.zip` (verified, Microsoft 2026-08-18)

## 공격자 인프라 — 가짜 설치/C2 (차단 대상) (31)
- aihealthring.com, cabinrentalsnc.com, chatbasedos.com, commercialroofingsd.com, dogtrainersgeorgia.com, fintelliganceai.com, homeinspectionsdelaware.com, intopython.com, lalandscapelighting.com, lumenagnet.com, marbellaresales.com, miamipcsupport.com, moldinspectiondayton.com, nailscanai.com, newjerseypetsitter.com, numericagent.com, oaklandwaterdamage.com, oklahomawarehousing.com, olympiapetemergency.com, peaecagent.com, plasmaticsystems.com, plethorawallet.com, premierrentalpurchase.com, ricewaterbeauty.com, rvieragent.com, sandiegotkd.com, secueragent.com, shiledagent.com, syracusefertilitycenter.com, vastbets.com, wvaeagent.com — 역할: MacSync Stealer C2/exfil 인프라 — 출처: Microsoft (verified, 2026-08-18, 68일 연속 재확인)

(신규 추가 없음 — 전체 목록은 `blocklists/domains.txt` 참조)

## 파일 해시 (5, 전부 미검증 — 상세는 `hashes/sha256.txt` 참조)
### SHA-256
- 변경 없음. 신규 해시 미확인.

## 호스트 IOC · 행위 (누적)
- 변경 없음. 전체 목록은 `host-iocs.md` 참조 (seed 경로/명령 + Microsoft verified URI/HTTP 패턴 + 다수의 미검증 맥락 서술, 68일 연속 안정).

## 이번 실행 변경사항
- 신규 인프라: 없음
- 신규 해시: 없음
- 승격(미검증→검증): 없음
- 폐기(sinkhole/takedown): 없음
- 신규 보고서: 없음 (Microsoft 1차 출처 68일 연속 동일 내용 재확인; ThreatFox·Beelzebub 68일 연속 DNS 차단; 신규 시도 5건(Huntress, GBHackers, CloudSEK, CIS, Microsoft TechCommunity — 모두 가짜 Claude 설치 + MacSync 직접 관련 보도로 WebSearch에서 재식별) 전부 DNS 조회 실패, 전부 기존에 이미 차단 이력이 있던 도메인)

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
(없음 — 검증된 IP 없음)
```

## 출처
- [Hunting MacSync Stealer infrastructure through behavioral pivots](https://www.microsoft.com/en-us/security/blog/2026/08/18/hunting-macsync-stealer-infrastructure-through-behavioral-pivots/) — 2026-08-18 — fetched
- [ThreatFox IOC 1893641](https://threatfox.abuse.ch/ioc/1893641/) — — blocked (DNS, 68일 연속)
- [Beelzebub — MacSync Stealer fake Claude Code Google Ads](https://beelzebub.ai/blog/macsync-stealer-fake-claude-code-google-ads/) — — blocked (DNS, 68일 연속)
- [Huntress — Fake Claude Install Guide Leads to MacSync Stealer and RAT](https://www.huntress.com/blog/macsync-stealer-rat-reverse-engineering) — — blocked (DNS, 재시도)
- [GBHackers — MacSync Stealer Uses 30 Rotating Domains](https://gbhackers.com/macsync-stealer-uses-30-rotating-domains/amp/) — — blocked (DNS, 재시도)
- [CloudSEK — MacSync Stealer SEO poisoning and ClickFix based macOS malware delivery chain](https://www.cloudsek.com/blog/macsync-stealer-seo-poisoning-and-clickfix-based-macos-malware-delivery-chain) — — blocked (DNS, 재시도)
- [CIS — MacSync Stealer Campaign Impacting U.S. SLTT macOS Users](https://www.cisecurity.org/insights/blog/macsync-stealer-campaign-impacting-us-sltt-macos-users) — — blocked (DNS, 재시도)
- [Microsoft Tech Community — Hunting Infostealers - macOS Threats](https://techcommunity.microsoft.com/blog/microsoftsecurityexperts/hunting-infostealers---macos-threats/4494435) — — blocked (DNS, 재시도)
- FSEC(금융보안원) 2026-09 보안 권고 — 2026-09 — seed(advisory)
